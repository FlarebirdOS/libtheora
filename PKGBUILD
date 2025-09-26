pkgname=libtheora
pkgver=1.2.0
pkgrel=1
pkgdesc="Standard encoder and decoder library for the Theora video compression format"
arch=('x86_64')
url="https://www.theora.org"
license=('BSD-3-Clause')
depends=(
    'glibc'
    'libogg'
)
makedepends=(
    'libpng'
    'libvorbis'
    'sdl12-compat'
)
source=(https://github.com/xiph/theora/archive/v${pkgver}/theora-${pkgver}.tar.gz)
sha256sums=(e0c35771b425c32a052ffb358a2aed14219340ab850b48dc85b01939c0513a31)

prepare() {
    cd theora-${pkgver}

    autoreconf -fi
}

build() {
    cd theora-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd theora-${pkgver}

    make DESTDIR=${pkgdir} install
}
