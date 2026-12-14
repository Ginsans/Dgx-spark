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

BACKUP="/mnt/backup/DGX-Spark-Golden-V2.0"
TARGET="/dev/nvme0n1"
MOUNT="/mnt/backup"

SOURCE_SERIAL="S8C2NG0YA55698"
BACKUP_SERIAL="00000000NACGBJR4"

NAMES=(unused efi root home var vartmp log audit docker data)

fail() {
    echo "ERROR: $*"
    exit 1
}

trap 'echo "RESTORE FAILED at line $LINENO"' ERR

# =====================================
# 1. Safety checks
# =====================================

[[ $EUID -eq 0 ]] \
    || fail "Run as root."

[[ "$(findmnt -n -o FSTYPE /)" == "overlay" ]] \
    || fail "Not running in Live Ubuntu."

mountpoint -q "$MOUNT" \
    || fail "Backup HDD not mounted."

[[ -b "$TARGET" ]] \
    || fail "Target disk not found."

OPTIONS=$(findmnt -n -o OPTIONS "$MOUNT")

[[ ",$OPTIONS," == *,ro,* ]] \
    || fail "Backup HDD must be read-only."

DEST=$(findmnt -n -o SOURCE "$MOUNT")

[[ "$DEST" != "$TARGET"* ]] \
    || fail "Backup HDD is on target disk."

BACKUP_DISK=$(lsblk -no PKNAME "$DEST")

[[ "$(lsblk -dn -o SERIAL "/dev/$BACKUP_DISK" | xargs)" == "$BACKUP_SERIAL" ]] \
    || fail "Backup HDD serial mismatch."

SERIAL=$(lsblk -dn -o SERIAL "$TARGET" | xargs)

[[ -n "$SERIAL" ]] \
    || fail "Cannot identify target serial."

[[ "$SERIAL" != "$SOURCE_SERIAL" ]] \
    || fail "This is the original Golden Image source disk!"

check_unmounted() {
    if lsblk -nr -o MOUNTPOINTS "$TARGET" \
        | grep -q '[^[:space:]]'; then
        fail "Target disk has mounted or active partitions."
    fi
}

check_unmounted

# Prevent concurrent restores
exec 9>/run/lock/dgx-restore.lock
flock -n 9 || fail "Another restore is running."

# =====================================
# 2. Validate Golden Image
# =====================================

cd "$BACKUP"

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

[[ -s SHA256SUMS ]] \
    || fail "SHA256SUMS missing."

for file in "${FILES[@]}"; do

    [[ -s "$file" ]] \
        || fail "Missing file: $file"

    grep -Fqx "$(grep -F "  $file" SHA256SUMS | head -1)" SHA256SUMS \
        || fail "Missing checksum: $file"

    grep -Eq "^[a-fA-F0-9]{64}  ${file//./\\.}$" SHA256SUMS \
        || fail "Invalid checksum entry: $file"

done

if compgen -G "*.partial" >/dev/null; then
    fail "Incomplete image files found."
fi

sha256sum -c SHA256SUMS

# =====================================
# 3. Validate disk size
# =====================================

SOURCE_SIZE=$(cat disk-size.txt)
TARGET_SIZE=$(blockdev --getsize64 "$TARGET")

SOURCE_SECTOR=$(cat sector-size.txt)
TARGET_SECTOR=$(blockdev --getss "$TARGET")

[[ "$SOURCE_SIZE" =~ ^[0-9]+$ ]] \
    || fail "Invalid source size."

[[ "$SOURCE_SECTOR" =~ ^[0-9]+$ ]] \
    || fail "Invalid sector size."

(( TARGET_SIZE >= SOURCE_SIZE )) \
    || fail "Target disk is smaller than source."

[[ "$SOURCE_SECTOR" == "$TARGET_SECTOR" ]] \
    || fail "Logical sector size mismatch."

# =====================================
# 4. Restore progress directory
# =====================================

IMAGE_ID=$(sha256sum SHA256SUMS | awk '{print $1}')

STATE="/root/restore-v2-state/${SERIAL}/${IMAGE_ID}"

mkdir -p "$STATE"

# =====================================
# 5. Confirmation
# =====================================

echo ""
echo "======================================"
echo "WARNING: DESTRUCTIVE RESTORE"
echo "======================================"

echo "Golden Image: $BACKUP"
echo "Target disk: $TARGET"
echo "Target serial: $SERIAL"
echo "Target bytes: $TARGET_SIZE"
echo "Progress directory: $STATE"

lsblk -o NAME,SIZE,MODEL,SERIAL,MOUNTPOINTS

echo ""
echo "ALL ORIGINAL DATA ON TARGET WILL BE LOST."

read -rp "Type RESTORE $SERIAL to continue: " CONFIRM

[[ "$CONFIRM" == "RESTORE $SERIAL" ]] \
    || fail "Restore cancelled."

check_unmounted

# =====================================
# 6. Restore GPT
# =====================================

if [[ ! -f "$STATE/gpt.done" ]]; then

    echo "Restoring GPT partition table..."

    sgdisk --load-backup="$BACKUP/gpt.bin" "$TARGET"

    sgdisk -e "$TARGET"

    partprobe "$TARGET"

    udevadm settle

    sgdisk -v "$TARGET"

    sync

    touch "$STATE/gpt.done"

else

    echo "GPT already restored. Skipping."

fi

check_unmounted

# Validate partition boundaries
for i in {1..9}; do

    PART="${TARGET}p${i}"

    [[ -b "$PART" ]] \
        || fail "Partition p${i} missing."

    read -r START END < <(
        awk -v p="$i" \
            '$1 == p && $2 ~ /^[0-9]+$/ && $3 ~ /^[0-9]+$/ {
                print $2, $3
                exit
            }' "$BACKUP/partition-table.txt"
    )

    EXPECTED=$(( (END - START + 1) * SOURCE_SECTOR ))

    ACTUAL_START=$(cat "/sys/class/block/$(basename "$PART")/start")

    [[ "$ACTUAL" == "$EXPECTED" ]] \
        || fail "Partition p${i} size mismatch."
5
    ACTUAL_START=$(lsblk -dn -o START "$PART")

    [[ "$ACTUAL_START" == "$(( START * SOURCE_SECTOR / 512 ))" ]] \
        || fail "Partition p${i} start mismatch."

done

# =====================================
# 7. Restore partitions p1-p9
# =====================================

for i in {1..9}; do

    PART="${TARGET}p${i}"
    NAME="${NAMES[$i]}"
    IMAGE="$BACKUP/p${i}-${NAME}.img.zst"

    check_unmounted

    if [[ -f "$STATE/p${i}.done" ]]; then

        echo "Partition p${i} already restored. Skipping."
        continue

    fi

    echo ""
    echo "======================================"
    echo "Restoring p${i}: $NAME"
    echo "Image: $IMAGE"
    echo "Target: $PART"
    echo "Started: $(date)"
    echo "======================================"

    zstd -dc "$IMAGE" \
        | partclone.restore \
            -s - \
            -O "$PART" \
            -L "$STATE/p${i}-restore.log"

    sync

    touch "$STATE/p${i}.done"

    echo "Completed: $(date)"

done

# =====================================
# 8. Verify all partitions restored
# =====================================

for i in {1..9}; do

    [[ -f "$STATE/p${i}.done" ]] \
        || fail "Partition p${i} not completed."

done

partprobe "$TARGET"

udevadm settle

sync

echo ""
echo "======================================"
echo "GOLDEN IMAGE V2.0 RESTORE COMPLETED"
echo "======================================"

lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS "$TARGET"

sgdisk -v "$TARGET"

echo ""
echo "Next: filesystem and UEFI checks."
echo "Do not connect to production network yet."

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
