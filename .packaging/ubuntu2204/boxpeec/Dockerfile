FROM foundationubuntu2204

ARG LLVMMINGW_NAME=llvm-mingw-20261202-ucrt-ubuntu-22.04-x86_64
ENV LLVMMINGW_PATH="/opt/$LLVMMINGW_NAME/bin"

RUN rm -rf /opt/box64; mkdir -p /opt/box64/
COPY ./ /opt/box64/
RUN ls -la /opt/box64/
ENV PATH="$LLVMMINGW_PATH:$PATH"
RUN cd /opt/box64; mkdir build; cd build; cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DARM_DYNAREC=ON -DARM64EC=ON -DNOBOX64=ON ..; make -j `nproc` box64ec
RUN ls -la /opt/box64/build/box64ec-prefix/src/box64ec-build/
RUN aarch64-w64-mingw32-strip --strip-unneeded /opt/box64/build/box64ec-prefix/src/box64ec-build/box64ec.dll
RUN mkdir -p /opt/deb/hangover-box64ec/DEBIAN /opt/deb/hangover-box64ec/usr/lib/wine/aarch64-windows /opt/deb/hangover-box64ec/usr/share/doc/hangover-box64ec
COPY DEBIAN /opt/deb/hangover-box64ec/DEBIAN/
RUN cp /opt/deb/hangover-box64ec/DEBIAN/copyright /opt/deb/hangover-box64ec/usr/share/doc/hangover-box64ec/; \
    cp /opt/box64/build/box64ec-prefix/src/box64ec-build/box64ec.dll /opt/deb/hangover-box64ec/usr/lib/wine/aarch64-windows/; \
    cd /opt/deb; mv hangover-box64ec hangover-box64ec_HOVERSION_arm64; \
    dpkg-deb -Zxz --build --root-owner-group  hangover-box64ec_HOVERSION_arm64
