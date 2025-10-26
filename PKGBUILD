pkgname=libdisplay-info
pkgver=0.3.0
pkgrel=1
pkgdesc="EDID and DisplayID library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/emersion/libdisplay-info"
license=('MIT')
depends=('glibc')
makedepends=(
    'hwdata'
    'meson'
    'python'
)
source=(https://gitlab.freedesktop.org/emersion/libdisplay-info/-/releases/${pkgver}/downloads/${pkgname}-${pkgver}.tar.xz)
sha256sums=(6ae77cd937f9cf7d1321d35c116062c4911e8447010a6a713ac4286f7a9d5987)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
