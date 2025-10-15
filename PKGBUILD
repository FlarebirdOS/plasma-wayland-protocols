pkgname=plasma-wayland-protocols
pkgver=1.19.0
pkgrel=1
pkgdesc="Plasma Specific Protocols for Wayland"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'qt6-qtbase'
)
source=(https://download.kde.org/stable/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(45679fe7a63c414f2c81793a62528fae6ccee584b6965719d7f9fc6dd48ba846)

build() {
    cd ${pkgname}-${pkgver}


    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
