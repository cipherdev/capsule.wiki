# Upgrade Capsule
***
CentOS 7.5
***
```
yum groupinstall -y "Development Tools"
yum install -y gcc make
yum install -y elfutils gnu-efi* popt*
git clone https://github.com/rhboot/efivar.git 
checkout -b tag35 35
make; make install 
git clone https://github.com/rhboot/fwupdate.git
make; make install
# Move shim*.efi to another location
mkdir ./shim_bk
mv /boot/efi/EFI/centos/shim*.efi ./shim_bk
# Keeping the GUID with command
fwupdate -l
# Apply capsule file: 
fwupdate -a {GUID} osprey-atfbios.cap
# Move back shim*.efi to /boot/efi/EFI/centos folder
mv ./shim_bk/shim*.efi /boot/efi/EFI/centos
reboot
```