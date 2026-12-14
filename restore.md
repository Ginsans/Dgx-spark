```
#Check the Serial number
sudo dmidecode -t system
```

```
sudo -i

```

```

apt update

apt install -y partclone gdisk zstd tmux

```

```
findmnt /

lsblk -o NAME,SIZE,FSTYPE,MODEL,SERIAL,MOUNTPOINTS
```


## If the HDD is /dev/sda1

```
# 1.
mkdir -p /mnt/backup

mount -t exfat -o ro /dev/sda1 /mnt/backup
```
```

findmnt /mnt/backup

df -hT /mnt/backup
```
```
BACKUP=/mnt/backup/DGX-Spark-Golden-V2.0
TARGET=/dev/nvme0n1
```
```
cd "$BACKUP"

du -sh .

ls -lh *.img.zst

ls -1 *.img.zst | wc -l

wc -l SHA256SUMS

sha256sum -c SHA256SUMS
```


Restore start
### 1. Tmux
```
tmux new -s restore-v2
```
```
nano /root/restore-golden.sh
```
```
#!/bin/bash

set -Eeuo pipefail

# ==================================================
# DGX Spark Golden Image V2.0 Restore Script
# Revision 2.2
# ==================================================

BACKUP="/mnt/backup/DGX-Spark-Golden-V2.0"
MOUNT="/mnt/backup"
TARGET="/dev/nvme0n1"

SOURCE_SERIAL="S8C2NG0YA55698"
BACKUP_SERIAL="00000000NACGBJR4"

NAMES=(
    unused
    efi
    root
    home
    var
    vartmp
    log
    audit
    docker
    data
)

PASS_COUNT=0
FAIL_COUNT=0

fail() {
    echo
    echo "ERROR: $*"
    exit 1
}

section() {
    echo
    echo "=================================================="
    echo "$*"
    echo "=================================================="
}

trap 'echo "RESTORE FAILED at line $LINENO"' ERR

# ==================================================
# 01 - Environment checks
# ==================================================

section "01 - Environment Checks"

[[ "$EUID" -eq 0 ]] \
    || fail "Run this script as root."

[[ "$(findmnt -n -o FSTYPE /)" == "overlay" ]] \
    || fail "Not running in Live Ubuntu."

for cmd in \
    sgdisk \
    partclone.restore \
    zstd \
    sha256sum \
    lsblk \
    blkid \
    blockdev \
    partprobe \
    udevadm \
    e2fsck \
    fsck.fat \
    flock
do
    command -v "$cmd" >/dev/null \
        || fail "Missing command: $cmd"
done

[[ -b "$TARGET" ]] \
    || fail "Target NVMe not found."

[[ "$(lsblk -dn -o TYPE "$TARGET")" == "disk" ]] \
    || fail "Target is not a whole disk."

# Prevent concurrent restore

mkdir -p /run/lock

exec 9>/run/lock/dgx-restore.lock

flock -n 9 \
    || fail "Another restore is running."

# ==================================================
# 02 - Backup HDD verification
# ==================================================

section "02 - Backup HDD Verification"

mountpoint -q "$MOUNT" \
    || fail "Backup HDD is not mounted."

BACKUP_DEVICE=$(findmnt -n -o SOURCE -M "$MOUNT")

BACKUP_FS=$(findmnt -n -o FSTYPE -M "$MOUNT")

BACKUP_OPTIONS=$(findmnt -n -o OPTIONS -M "$MOUNT")

[[ "$BACKUP_FS" == "exfat" ]] \
    || fail "Unexpected backup filesystem."

[[ ",$BACKUP_OPTIONS," == *,ro,* ]] \
    || fail "Backup HDD must be mounted read-only."

BACKUP_PARENT=$(lsblk -dn -o PKNAME "$BACKUP_DEVICE" | xargs)

[[ -n "$BACKUP_PARENT" ]] \
    || fail "Cannot identify backup disk."

[[ "/dev/$BACKUP_PARENT" != "$TARGET" ]] \
    || fail "Backup HDD and target disk are identical."

ACTUAL_BACKUP_SERIAL=$(
    lsblk -dn -o SERIAL "/dev/$BACKUP_PARENT" | xargs
)

[[ "$ACTUAL_BACKUP_SERIAL" == "$BACKUP_SERIAL" ]] \
    || fail "Backup HDD serial mismatch."

[[ -d "$BACKUP" ]] \
    || fail "Golden Image directory not found."

echo "Backup device : $BACKUP_DEVICE"
echo "Backup serial : $ACTUAL_BACKUP_SERIAL"
echo "Backup FS     : $BACKUP_FS"
echo "Backup mode   : Read-only"

# ==================================================
# 03 - Target NVMe verification
# ==================================================

section "03 - Target NVMe Verification"

TARGET_SERIAL=$(lsblk -dn -o SERIAL "$TARGET" | xargs)

[[ -n "$TARGET_SERIAL" ]] \
    || fail "Cannot identify target serial."

[[ "$TARGET_SERIAL" != "$SOURCE_SERIAL" ]] \
    || fail "Target is the original Golden Image source disk!"

check_unmounted() {

    local MOUNT_STATUS

    MOUNT_STATUS=$(lsblk -nr -o MOUNTPOINTS "$TARGET")

    if [[ "$MOUNT_STATUS" =~ [^[:space:]] ]]; then
        fail "Target disk has mounted or active partitions."
    fi

    local NODE
    local HOLDER

    while read -r NODE; do

        for HOLDER in "/sys/class/block/$NODE/holders/"*; do
            [[ ! -e "$HOLDER" ]] \
                || fail "Target device $NODE has an active holder."
        done

    done < <(lsblk -nr -o KNAME "$TARGET")
}

check_unmounted

echo "Target disk   : $TARGET"
echo "Target serial : $TARGET_SERIAL"

# ==================================================
# 04 - Golden Image files verification
# ==================================================

section "04 - Golden Image Files"

FILES=(
    gpt.bin
    disk-size.txt
    sector-size.txt
    partition-table.txt
    lsblk.txt
    blkid.txt
    backup-date.txt
)

for i in {1..9}; do

    FILES+=("p${i}-${NAMES[$i]}.img.zst")

done

[[ -s "$BACKUP/SHA256SUMS" ]] \
    || fail "SHA256SUMS missing."

for FILE in "${FILES[@]}"; do

    [[ -s "$BACKUP/$FILE" ]] \
        || fail "Missing image file: $FILE"

    ENTRY_COUNT=$(
        awk -v name="$FILE" \
            '$2 == name {count++}
             END {print count+0}' \
            "$BACKUP/SHA256SUMS"
    )

    [[ "$ENTRY_COUNT" -eq 1 ]] \
        || fail "Missing or duplicate checksum: $FILE"

    echo "PASS: $FILE"

done

if compgen -G "$BACKUP/*.partial" >/dev/null; then
    fail "Incomplete image files detected."
fi

echo "All expected files are present."

# ==================================================
# 05 - SHA256 verification
# ==================================================

section "05 - SHA256 Verification"

CHECKSUM_COUNT=$(wc -l < "$BACKUP/SHA256SUMS")

[[ "$CHECKSUM_COUNT" -eq 16 ]] \
    || fail "Expected 16 SHA256 entries."

(
    cd "$BACKUP"
    sha256sum --strict -c SHA256SUMS
) || fail "SHA256 verification failed."

echo "All SHA256 checks passed."

# ==================================================
# 06 - Disk size and sector checks
# ==================================================

section "06 - Disk Size and Sector Checks"

SOURCE_SIZE=$(tr -d '[:space:]' < "$BACKUP/disk-size.txt")

SOURCE_SECTOR=$(tr -d '[:space:]' < "$BACKUP/sector-size.txt")

TARGET_SIZE=$(blockdev --getsize64 "$TARGET")

TARGET_SECTOR=$(blockdev --getss "$TARGET")

[[ "$SOURCE_SIZE" =~ ^[0-9]+$ ]] \
    || fail "Invalid source disk size."

[[ "$SOURCE_SECTOR" =~ ^[0-9]+$ ]] \
    || fail "Invalid source sector size."

(( SOURCE_SIZE > 0 && SOURCE_SECTOR > 0 )) \
    || fail "Invalid source disk metadata."

(( TARGET_SIZE >= SOURCE_SIZE )) \
    || fail "Target disk is smaller than source."

[[ "$SOURCE_SECTOR" == "$TARGET_SECTOR" ]] \
    || fail "Logical sector size mismatch."

echo "Source bytes   : $SOURCE_SIZE"
echo "Target bytes   : $TARGET_SIZE"
echo "Source sector  : $SOURCE_SECTOR"
echo "Target sector  : $TARGET_SECTOR"

# ==================================================
# 07 - Restore progress
# ==================================================

section "07 - Restore Progress"

IMAGE_ID=$(
    sha256sum "$BACKUP/SHA256SUMS" | awk '{print $1}'
)

STATE="/root/restore-v2-state/${TARGET_SERIAL}/${IMAGE_ID}"

mkdir -p "$STATE"

echo "Progress directory: $STATE"

if [[ -f "$STATE/gpt.done" ]]; then

    echo "Previous GPT restore record found."
    echo "Resume only if the target disk has not been"
    echo "booted or modified since the interrupted restore."

    find "$STATE" -maxdepth 1 -name '*.done' -print

    read -rp "Type RESUME or RESTART: " MODE

    case "$MODE" in

        RESUME)
            echo "Resuming previous restore."
            ;;

        RESTART)
            find "$STATE" -maxdepth 1 \
                -name '*.done' -type f -delete
            echo "Starting a complete restore."
            ;;

        *)
            fail "Invalid selection."
            ;;

    esac

else

    if compgen -G "$STATE/p*.done" >/dev/null; then
        fail "Partition records exist without GPT record."
    fi

fi

# ==================================================
# 08 - Final confirmation
# ==================================================

section "08 - Final Confirmation"

lsblk -o NAME,SIZE,FSTYPE,MODEL,SERIAL,MOUNTPOINTS

echo
echo "Golden Image  : $BACKUP"
echo "Target disk   : $TARGET"
echo "Target serial : $TARGET_SERIAL"
echo "Target bytes  : $TARGET_SIZE"
echo
echo "WARNING:"
echo "ALL EXISTING DATA ON TARGET WILL BE OVERWRITTEN."
echo

read -rp "Type RESTORE $TARGET_SERIAL to continue: " CONFIRM

[[ "$CONFIRM" == "RESTORE $TARGET_SERIAL" ]] \
    || fail "Restore cancelled."

check_unmounted

# ==================================================
# 09 - GPT restore
# ==================================================

section "09 - GPT Partition Table Restore"

if [[ ! -f "$STATE/gpt.done" ]]; then

    sgdisk --load-backup="$BACKUP/gpt.bin" "$TARGET"

    sgdisk -e "$TARGET"

    partprobe "$TARGET"

    udevadm settle

    sync

    sgdisk -v "$TARGET"

    touch "$STATE/gpt.done"

else

    echo "GPT already restored. Skipping."

    partprobe "$TARGET"

    udevadm settle

    sgdisk -v "$TARGET"

fi

check_unmounted

# ==================================================
# 10 - Partition boundaries verification
# ==================================================

section "10 - Partition Boundaries Verification"

for i in {1..9}; do

    PART="${TARGET}p${i}"

    [[ -b "$PART" ]] \
        || fail "Partition p${i} is missing."

    START=""
    END=""

    read -r START END < <(
        awk -v p="$i" '
            $1 == p &&
            $2 ~ /^[0-9]+$/ &&
            $3 ~ /^[0-9]+$/ {
                print $2, $3
                exit
            }
        ' "$BACKUP/partition-table.txt"
    ) || fail "Cannot read p${i} partition metadata."

    [[ "$START" =~ ^[0-9]+$ ]] \
        || fail "Invalid start sector for p${i}."

    [[ "$END" =~ ^[0-9]+$ ]] \
        || fail "Invalid end sector for p${i}."

    (( END >= START )) \
        || fail "Invalid partition boundaries."

    EXPECTED_SIZE=$(
        (echo $(( (END - START + 1) * SOURCE_SECTOR )))
    )

    ACTUAL_SIZE=$(blockdev --getsize64 "$PART")

    EXPECTED_START=$(( START * SOURCE_SECTOR / 512 ))

    SYSFS_START="/sys/class/block/$(basename "$PART")/start"

    [[ -r "$SYSFS_START" ]] \
        || fail "Cannot read p${i} kernel start sector."

    ACTUAL_START=$(cat "$SYSFS_START")

    [[ "$ACTUAL_SIZE" =~ ^[0-9]+$ ]] \
        || fail "Invalid actual partition size."

    [[ "$ACTUAL_START" =~ ^[0-9]+$ ]] \
        || fail "Invalid actual start sector."

    (( ACTUAL_SIZE == EXPECTED_SIZE )) \
        || fail "Partition p${i} size mismatch."

    (( ACTUAL_START == EXPECTED_START )) \
        || fail "Partition p${i} start mismatch."

    printf "p%s %-8s Size=%s Start=%s [PASS]\n" \
        "$i" \
        "${NAMES[$i]}" \
        "$ACTUAL_SIZE" \
        "$ACTUAL_START"

done

echo "All nine partition boundaries verified."

# ==================================================
# 11 - Restore partition images
# ==================================================

section "11 - Restore Partition Images"

for i in {1..9}; do

    PART="${TARGET}p${i}"
    NAME="${NAMES[$i]}"
    IMAGE="$BACKUP/p${i}-${NAME}.img.zst"

    check_unmounted

    mountpoint -q "$MOUNT" \
        || fail "Backup HDD disconnected."

    [[ "$(findmnt -n -o SOURCE -M "$MOUNT")" == "$BACKUP_DEVICE" ]] \
        || fail "Backup device changed."

    [[ "$(lsblk -dn -o SERIAL "$TARGET" | xargs)" == "$TARGET_SERIAL" ]] \
        || fail "Target disk changed."

    if [[ -f "$STATE/p${i}.done" ]]; then

        echo "p${i} $NAME already restored. Skipping."

        continue

    fi

    section "Restoring p${i} - $NAME"

    echo "Image   : $IMAGE"
    echo "Target  : $PART"
    echo "Started : $(date)"

    zstd -dc "$IMAGE" \
        | partclone.restore \
            -s - \
            -O "$PART" \
            -L "$STATE/p${i}-restore.log"

    sync

    touch "$STATE/p${i}.done"

    echo "Completed: $(date)"
    echo "p${i} $NAME [RESTORE PASS]"

done

# ==================================================
# 12 - Restore completion verification
# ==================================================

section "12 - Restore Completion Verification"

for i in {1..9}; do

    [[ -f "$STATE/p${i}.done" ]] \
        || fail "Partition p${i} restore incomplete."

    echo "p${i} ${NAMES[$i]} [PASS]"

done

partprobe "$TARGET"

udevadm settle

sync

check_unmounted

# ==================================================
# 13 - Filesystem UUID verification
# ==================================================

section "13 - Filesystem UUID Verification"

for i in {1..9}; do

    PART="${TARGET}p${i}"

    EXPECTED_UUID=$(
        awk -v p="/dev/nvme0n1p${i}:" \
            '$1 == p {print; exit}' \
            "$BACKUP/blkid.txt" \
        | sed -n 's/.* UUID="\([^"]*\)".*/\1/p'
    )

    ACTUAL_UUID=$(
        blkid -p -s UUID -o value "$PART" || true
    )

    if [[ -n "$EXPECTED_UUID" &&
          "$EXPECTED_UUID" == "$ACTUAL_UUID" ]]; then

        echo "p${i}: UUID PASS ($ACTUAL_UUID)"

        PASS_COUNT=$((PASS_COUNT + 1))

    else

        echo "p${i}: UUID FAIL"
        echo "Expected: $EXPECTED_UUID"
        echo "Actual  : $ACTUAL_UUID"

        FAIL_COUNT=$((FAIL_COUNT + 1))

    fi

done

# ==================================================
# 14 - EFI filesystem verification
# ==================================================

section "14 - EFI Filesystem Verification"

check_unmounted

if fsck.fat -n "${TARGET}p1"; then

    echo "p1 EFI filesystem [PASS]"

    PASS_COUNT=$((PASS_COUNT + 1))

else

    echo "p1 EFI filesystem [FAIL]"

    FAIL_COUNT=$((FAIL_COUNT + 1))

fi

# ==================================================
# 15 - EXT4 filesystem verification
# ==================================================

section "15 - EXT4 Filesystem Verification"

for i in {2..9}; do

    check_unmounted

    echo
    echo "Checking p${i} - ${NAMES[$i]}"

    if e2fsck -fn "${TARGET}p${i}"; then

        echo "p${i} filesystem [PASS]"

        PASS_COUNT=$((PASS_COUNT + 1))

    else

        echo "p${i} filesystem [FAIL]"

        FAIL_COUNT=$((FAIL_COUNT + 1))

    fi

done

# ==================================================
# 16 - Final GPT and disk status
# ==================================================

section "16 - Final GPT and Disk Status"

sgdisk -v "$TARGET"

lsblk -o NAME,SIZE,START,FSTYPE,UUID,MOUNTPOINTS "$TARGET"

sync

# ==================================================
# 17 - Final result
# ==================================================

section "17 - Final Restore Result"

echo "Golden Image : DGX-Spark-Golden-V2.0"
echo "Target       : $TARGET"
echo "Serial       : $TARGET_SERIAL"
echo "Partitions   : 9/9 restored"
echo
echo "Verification PASS : $PASS_COUNT"
echo "Verification FAIL : $FAIL_COUNT"
echo
echo "Restore logs:"
echo "$STATE"

if (( FAIL_COUNT > 0 )); then

    echo
    echo "RESTORE COMPLETED WITH VERIFICATION ERRORS."
    echo "Do not boot until errors are reviewed."

    exit 1

fi

touch "$STATE/verification.done"

echo
echo "==============================================="
echo "GOLDEN IMAGE V2.0 RESTORE COMPLETED"
echo "ALL FILESYSTEM AND UUID CHECKS PASSED"
echo "==============================================="
echo
echo "Next steps:"
echo "1. Verify UEFI boot entry."
echo "2. Configure hostname and machine identity."
echo "3. Configure management and RDMA IP."
echo "4. Safely unmount backup HDD."
echo "5. Boot DGX OS and perform system verification."
```


After save
```
chmod 700 /root/restore-golden.sh

bash -n /root/restore-golden.sh
```
Start restore
```
/root/restore-golden.sh

```
