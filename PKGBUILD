pkgname=xorg-xlsatoms
pkgver=1.1.4
pkgrel=1
pkgdesc="List interned atoms defined on server"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-apps' 'xorg')
depends=('libxcb')
makedepends=(
    'xorgproto'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(f4bfa15f56c066d326a5d5b292646708f25b9247506840b9047cd2687dcc71b7)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
