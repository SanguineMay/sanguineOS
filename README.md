# sanguineOS
my fedora based distro, trying my best to make it work

after installing, run 
cat > ~/restore-sanguineos.sh <<'EOF'
#!/bin/bash
FILE="$1"
TARGET="$2"
xz -d -c "$FILE" | sudo dd of="$TARGET" bs=4M status=progress
echo "Done. Reboot."
EOF
chmod +x ~/restore-sanguineos.sh   

then run

./restore-sanguineos.sh sanguineos.img.xz /dev/sda

to boot into sanguine OS
