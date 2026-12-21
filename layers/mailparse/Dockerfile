ARG PHP_VERSION
ARG BREF_VERSION
FROM bref/build-php-$PHP_VERSION:$BREF_VERSION AS ext

ENV LD_LIBRARY_PATH=/usr/lib:/usr/lib64:$LD_LIBRARY_PATH
RUN dnf install -y re2c

RUN curl -Ls https://pecl.php.net/get/mailparse-3.2.2 | tar xzC /tmp && \
    cd /tmp/mailparse-* && \
    phpize && ./configure && make -j $(nproc) && make install
RUN cp `php-config --extension-dir`/mailparse.so /tmp/mailparse.so
RUN echo 'extension=mailparse.so' > /tmp/ext.ini

# Build the final image with just the files we need
FROM scratch

# Copy things we installed to the final image
COPY --from=ext /tmp/mailparse.so /opt/bref/extensions/mailparse.so
COPY --from=ext /tmp/ext.ini /opt/bref/etc/php/conf.d/ext-mailparse.ini
