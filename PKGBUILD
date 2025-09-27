pkgname=sratom
pkgver=0.6.18
pkgrel=1
pkgdesc="An LV2 Atom RDF serialisation library"
arch=('x86_64')
url="https://drobilla.net/software/sratom.html"
license=('ISC')
depends=(
    'glibc'
    'lv2'
    'serd'
    'sord'
)
makedepends=('meson')
source=(https://download.drobilla.net/${pkgname}-${pkgver}.tar.xz)
sha256sums=(4c6a6d9e0b4d6c01cc06a8849910feceb92e666cb38779c614dd2404a9931e92)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D docs=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
