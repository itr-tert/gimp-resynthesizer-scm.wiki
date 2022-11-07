```bash
#!/usr/bin/env bash

PACKAGE_VERSION=1

function main() {

    test -f "autogen.sh" || {
	echo "autogen.sh not found"
	return 1
    }

    rm -rf packaging/tmp/ || return 1

    mkdir -p packaging/tmp/deb packaging/tmp/deb/DEBIAN || return 1

    local prefix="$(readlink -f packaging/tmp/deb/usr)" || {
	echo "packaging/tmp/deb/usr not found"
	return 1
    }
    
    ./autogen.sh --prefix="$(readlink -f packaging/tmp/deb/usr)" || return 1

    make install || return 1

    echo
    ( cd packaging/tmp/deb/;
      find usr -type f -exec md5sum {} \; ) |
	tee -a packaging/tmp/deb/DEBIAN/md5sums || return 1

    echo
    local version=$(git log --pretty=format:"%ad" --date="short"  -n 1 | sed -e 's/-//g') || return 1

    (cat <<EOF
Package: gimp-resynthesizer-scm
Section: main/graphics
Priority: optional
Architecture: amd64
Maintainer: itr tert <itr.tert+code@gmail.com>
Depends: libx11-6, libxau6, libxcomposite1, libatk1.0-0, libbabl-0.1-0, libblkid1, libbrotli1, libbsd0, libc6, libcairo2, libdatrie1, libexiv2-27, libexpat1, libffi8, libfontconfig1, libfreetype6, libfribidi0, libgcc-s1, libgdk-pixbuf-2.0-0, libgegl-0.4-0, libgexiv2-2, libgimp2.0, libglib2.0-0, libgraphite2-3, libgtk2.0-0, libgtk3-nocsd0, libharfbuzz0b, libjpeg-turbo8, liblcms2-2, libmd0, libmount1, libpango-1.0-0, libpangocairo-1.0-0, libpangoft2-1.0-0, libpcre2-8-0, libpcre3, libpixman-1-0, libpng16-16, libselinux1, libthai0, libuuid1, libxcb-render0, libxcb-shm0, libxcb1, libxcursor1, libxdamage1, libxdmcp6, libxext6, libxfixes3, libxi6, libxinerama1, libxrandr2, libxrender1, zlib1g
Description: resynthesizer plugin for GIMP 2.x without python-fu
EOF
    ) > packaging/tmp/deb/DEBIAN/control
    
    echo "Version: ${version}-${PACKAGE_VERSION}" | tee -a packaging/tmp/deb/DEBIAN/control || return 1

    local size="$(du -ks packaging/tmp/deb/usr)" || return 1
    size=$(echo "$size" | cut -f1)
    
    echo "Installed-Size: ${size}" | tee -a packaging/tmp/deb/DEBIAN/control || return 1

    fakeroot dpkg-deb --build packaging/tmp/deb || return 1

    mv packaging/tmp/deb.deb packaging/gimp-resynthesizer-scm.deb

    echo
    ls -ls packaging/gimp-resynthesizer-scm.deb
}

main
```