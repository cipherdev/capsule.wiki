# Upgrade Capsule
***
### CentOS 7.5
```
# Install the tools to development
yum groupinstall -y "Development Tools"
yum install -y gcc make wget
yum install -y elfutils gnu-efi* popt*
# Git the source 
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
# Cold reboot, at UEFI will to update new firmware
reboot
```
***
### Oracle Linux
```
# Install the tools to development
yum update -y
yum groupinstall -y "Development Tools"
yum install -y gcc make wget

# Add repo
vi /etc/yum.repos.d/public-yum-ol7.repo
[tools_repo]
name=Tools need to install gnu-efi elfutils popt ($basearch)
baseurl=http://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-oracle
gpgcheck=0
# Install the package
yum install -y gnu-efi* elfutils* popt* libfwup*
# Git the source 
git clone https://github.com/rhboot/efivar.git
checkout -b tag35 35
make; make install 
git clone https://github.com/rhboot/fwupdate.git
make; make install
# Move shim*.efi to another location
mkdir ./shim_bk
mv /boot/efi/EFI/redhat/shim*.efi ./shim_bk
# Keeping the GUID with command
fwupdate -l
# Apply capsule file: 
fwupdate -a {GUID} osprey-atfbios.cap
# Move back shim*.efi to /boot/efi/EFI/redhat folder
mv ./shim_bk/shim*.efi /boot/efi/EFI/redhat/
# Cold reboot, at UEFI will to update new firmware
reboot
```
***
Add repository
```
[tools_repo]
name=Tools need to install fwupdate elfutils popt efivar ($basearch)
baseurl=http://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-oracle
gpgcheck=0
```
# Download the tool to fwupdate
```
mkdir pkg; pushd pkg
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/elfutils-0.170-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/elfutils-default-yama-scope-0.170-4.el7.noarch.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/elfutils-devel-0.170-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/elfutils-libelf-0.170-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/elfutils-libelf-devel-0.170-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/elfutils-libs-0.170-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/popt-1.13-16.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/popt-devel-1.13-16.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/efivar-31-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/efivar-libs-31-4.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/fwupdate-9-8.0.1.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/fwupdate-efi-9-8.0.1.el7.aarch64.rpm
wget https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/getPackage/fwupdate-libs-9-8.0.1.el7.aarch64.rpm
```
***
Signed Shim Sercure Boot
```
efibootmgr -v
-> List the 

***
```
$ tree 
.
├── FWUPDATE.SH
├── package
│   ├── centos7.5
│   │   ├── efivar-35-4.el7.centos.a.aarch64.rpm
│   │   ├── efivar-debuginfo-35-4.el7.centos.a.aarch64.rpm
│   │   ├── efivar-devel-35-4.el7.centos.a.aarch64.rpm
│   │   ├── efivar-libs-35-4.el7.centos.a.aarch64.rpm
│   │   ├── fwupdate-12-2.el7.centos.a.aarch64.rpm
│   │   ├── fwupdate-debuginfo-12-2.el7.centos.a.aarch64.rpm
│   │   ├── fwupdate-devel-12-2.el7.centos.a.aarch64.rpm
│   │   ├── fwupdate-efi-12-2.el7.centos.a.aarch64.rpm
│   │   └── fwupdate-libs-12-2.el7.centos.a.aarch64.rpm
│   └── oracle7.5
│       ├── efivar-35-4.el7.aarch64.rpm
│       ├── efivar-debuginfo-35-4.el7.aarch64.rpm
│       ├── efivar-devel-35-4.el7.aarch64.rpm
│       ├── efivar-libs-35-4.el7.aarch64.rpm
│       ├── fwupdate-12-2.el7.aarch64.rpm
│       ├── fwupdate-debuginfo-12-2.el7.aarch64.rpm
│       ├── fwupdate-devel-12-2.el7.aarch64.rpm
│       ├── fwupdate-efi-12-2.el7.aarch64.rpm
│       └── fwupdate-libs-12-2.el7.aarch64.rpm
├── README
├── SOURCES
│   ├── efivar-35.tar.bz2
│   └── fwupdate-12.tar.bz2
└── SPECS
    ├── efivar.spec
    └── fwupdate.spec
```
***
