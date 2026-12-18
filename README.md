# dead-stick-triage
dead-stick-triage: Görünüyor ama açılmayan USB ve diskler için veri kaybını artırmadan güvenli ön tanı aracı.
#!/usr/bin/env bash
set -u

TARGET="${1:-}"
OUT="dead_stick_report_$(date +%Y%m%d_%H%M%S).txt"

print_report() {
  echo "=============================================="
  echo "       SYS-SALVAGE DEAD-STICK TRIAGE          "
  echo "=============================================="
  echo "Tarih    : $(date)"
  echo "Host     : $(hostname)"
  echo "Kernel   : $(uname -r)"
  echo "Mod      : Salt-okunur (yazma/mount yapmaz)"

  echo ""
  echo "[1] BLOK CIHAZLAR"
  lsblk -o NAME,TRAN,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL 2>/dev/null || lsblk

  echo ""
  echo "[2] SON USB / DISK / I/O HATALARI (dmesg)"
  if command -v dmesg >/dev/null 2>&1; then
    dmesg -T 2>/dev/null | grep -iE "usb|sd[a-z]|nvme|i/o error|sense|reset|medium error|blk_update" | tail -n 25 || true
  else
    echo "dmesg erişimi yok (sudo ile dene)."
  fi

  if [ -n "$TARGET" ]; then
    DEV_PATH="/dev/${TARGET#/dev/}"
    echo ""
    echo "[3] HEDEF DETAY: $DEV_PATH"
    if [ ! -e "$DEV_PATH" ]; then
      echo "Uyarı: $DEV_PATH bulunamadı (bağlantı kopuyor olabilir)."
    else
      if command -v udevadm >/dev/null 2>&1; then
        udevadm info --query=all --name="$DEV_PATH" 2>/dev/null | grep -E "ID_VENDOR=|ID_MODEL=|ID_SERIAL_SHORT=|ID_BUS=" | head -n 10 || true
      fi
      if command -v smartctl >/dev/null 2>&1; then
        echo "--- SMART Özeti ---"
        smartctl -H "$DEV_PATH" 2>/dev/null || echo "SMART okunamadı (USB köprüsü desteklemiyor olabilir)."
      fi
    fi
  fi

  echo ""
  echo "[4] ONERI"
  echo "- Sürekli kopma veya I/O error varsa önce kabloyu/portu değiştir."
  echo "- Kritik veri varsa fsck veya format deneme; önce imaj alma (ddrescue) planla."
  echo "=============================================="
}

if [ "${2:-}" = "--save" ] || [ "$TARGET" = "--save" ]; then
  if [ "$TARGET" = "--save" ]; then TARGET=""; fi
  print_report | tee "$OUT"
  echo "Rapor kaydedildi: $OUT"
else
  print_report
  echo "Raporu kaydetmek için: ./dead-stick-triage.sh [sdb] --save"
fi
