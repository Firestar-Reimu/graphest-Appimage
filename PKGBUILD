_pkgname=graphest

pkgname="${_pkgname}"-appimage
pkgver=1.8.2
pkgrel=2
pkgdesc="A faithful graphing calculator"
arch=('x86_64')
url="https://github.com/unageek/graphest"
license=('MIT')
depends=('zlib' 'hicolor-icon-theme' 'fuse2')
options=(!strip)

_appimage="${_pkgname}-${pkgver}.AppImage"

source_x86_64=(
  "${_appimage}::https://github.com/Firestar-Reimu/graphest-Appimage/releases/download/v${pkgver}/${_appimage}"
  "https://raw.githubusercontent.com/unageek/graphest/v${pkgver}/LICENSE"
  "graphest.desktop"
  "graphest.png"
)

sha256sums_x86_64=(
  "0ae01f2b795a097cc50ab613f91ed505b4582cc89acc777e2b603396fe759569"
  "80f8a633221a660d368fa5f4acb388f788b2cff599d91b5027147e005f4e0f78"
  "SKIP"
  "SKIP"
)

package() {
    # AppImage
    install -Dm755 "${srcdir}/${_appimage}" \
        "${pkgdir}/opt/${pkgname}/${pkgname}.AppImage"

    # Symlink executable
    install -dm755 "${pkgdir}/usr/bin"
    ln -s "/opt/${pkgname}/${pkgname}.AppImage" \
        "${pkgdir}/usr/bin/${_pkgname}"

    # Desktop file (use our own)
    install -Dm644 "${srcdir}/graphest.desktop" \
        "${pkgdir}/usr/share/applications/graphest.desktop"

    # Icons (install 256x256 instead of 1024x1024)
    install -Dm644 \
        "${srcdir}/graphest.png" \
        "${pkgdir}/usr/share/icons/hicolor/256x256/apps/graphest.png"

    # License
    install -dm755 "${pkgdir}/usr/share/licenses/${pkgname}"
    ln -s "/opt/${pkgname}/LICENSE" \
        "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

