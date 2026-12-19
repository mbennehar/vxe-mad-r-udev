pkgname=vxe-mad-r-udev
pkgver=1.0.0
pkgrel=1
pkgdesc="udev rule for the VXE MAD R 8K Dongle (WebHID configurator)"
arch=('any')
url="https://github.com/mbennehar/vxe-mad-r-udev"
license=('WTFPL')
depends=('systemd-libs')
install="${pkgname}.install"
source=("70-vxe-mad-r.rules")
sha256sums=('SKIP')

package() {
    install -Dm644 "70-vxe-mad-r.rules" "${pkgdir}/usr/lib/udev/rules.d/70-vxe-mad-r.rules"
}
