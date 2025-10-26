pkgname=ebook-tools
pkgver=0.2.2
pkgrel=1
pkgdesc="Tools for accessing and converting various ebook file formats"
arch=('x86_64')
url="https://sourceforge.net/projects/ebook-tools"
license=('MIT')
depends=(
    'bash'
    'convertlit'
    'glibc'
    'libxml2'
    'libzip'
)
makedepends=('cmake')
source=(https://downloads.sourceforge.net/ebook-tools/${pkgname}-${pkgver}.tar.gz
    crash-fix.patch)
sha256sums=(cbc35996e911144fa62925366ad6a6212d6af2588f1e39075954973bbee627ae
    ad556ce08909727a6022c9f1632086ccb8623a81a4f39cd34722e22116e14527)

prepare() {
    cd ${pkgname}-${pkgver}

    # https://sourceforge.net/p/ebook-tools/bugs/8/
    patch -p2 -i ${srcdir}/crash-fix.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LIB_SUFFIX=64
        -D BUILD_SHARED_LIBS=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
