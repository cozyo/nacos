# Build context contains the complete source-built Nacos 3.3.1 release directory.
# The matching official image supplies its Docker entrypoint and environment mapping.
FROM nacos/nacos-server:v3.3.1

COPY nacos/ /tmp/cozyo-nacos/
COPY adapter.jar /tmp/nacos-api-legacy-adapter.jar

RUN test -s /tmp/cozyo-nacos/target/nacos-server.jar \
    && test -s /tmp/cozyo-nacos/plugins/default-auth-plugin-3.3.1.jar \
    && cp /home/nacos/conf/application.properties /tmp/docker-application.properties \
    && rm -rf /home/nacos/target /home/nacos/plugins \
    && cp -a /tmp/cozyo-nacos/target /home/nacos/target \
    && cp -a /tmp/cozyo-nacos/plugins /home/nacos/plugins \
    && cp -a /tmp/cozyo-nacos/conf/. /home/nacos/conf/ \
    && cp /tmp/docker-application.properties /home/nacos/conf/application.properties \
    && cp -a /tmp/cozyo-nacos/bin/. /home/nacos/bin/ \
    && cp /tmp/nacos-api-legacy-adapter.jar /home/nacos/plugins/ \
    && rm -rf /tmp/cozyo-nacos /tmp/nacos-api-legacy-adapter.jar /tmp/docker-application.properties
