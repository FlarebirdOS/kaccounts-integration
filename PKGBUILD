pkgname=kaccounts-integration
pkgver=25.08.2
pkgrel=1
pkgdesc="Online account management system and its Plasma integration components"
arch=('x86_64')
url="https://www.kde.org"
license=('GPL-2.0-or-later')
depends=(
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'ki18n'
    'kio'
    'kirigami'
    'kwallet'
    'libaccounts-qt'
    'qt6-qtbase'
    'signon-kwallet-extension'
    'signon-plugin-oauth2'
    'signon-ui'
    'signond'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
    'qcoro'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(a5e06e0166949bf2de995753517edb553fa25eedd9eee5ac309f2f3ac1d988ee)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
