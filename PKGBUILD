pkgname=python-six
pkgver=1.17.0
pkgrel=1
pkgdesc="Python 3 compatibility utilities"
arch=('x86_64')
url="https://pypi.python.org/pypi/six/"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/benjaminp/six/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(32f3ae8f39a23ff9458d84c90e00cf042e5432ccb61c8991a5e437e7eacd83c6)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build -nw
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
