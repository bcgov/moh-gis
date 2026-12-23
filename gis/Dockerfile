FROM maven:3.9-eclipse-temurin-25-noble AS build-stage
RUN mkdir -p /home/gis
COPY gis/GIS-ear /home/gis/GIS-ear
COPY gis/GIS-ejb /home/gis/GIS-ejb
COPY gis/GIS-war /home/gis/GIS-war
COPY gis/pom.xml /home/gis

RUN mvn -f /home/gis/pom.xml clean package

FROM payara/server-full:7.2026.10-jdk25
RUN mkdir -p /opt/payara/.ssh
RUN chmod 700 /opt/payara/.ssh

# the two lines below can't be used in the github workflow because the files don't exist
# uncomment them for local development, but leave them commented in the repo
# COPY id_rsa /opt/payara/.ssh/id_rsa
# COPY known_hosts /opt/payara/.ssh/known_hosts

# use these five lines instead to get the keys from build args
# the github workflow needs these lines, comment them out for local development
ARG ID_RSA
ARG KNOWN_HOSTS
RUN echo $ID_RSA | base64 -d > /opt/payara/.ssh/id_rsa
RUN echo $KNOWN_HOSTS | base64 -d > /opt/payara/.ssh/known_hosts
RUN chmod 600 /opt/payara/.ssh/id_rsa /opt/payara/.ssh/known_hosts

# Add extra CA certificates (the SwissSign root and intermediates) to Payara's truststore.
# SSL_TRUST_BASE64 is a base64-encoded PEM bundle of one or more certificates. The build
# skips this step if it is empty (for example in local development builds).
ARG SSL_TRUST_BASE64
RUN if [ -n "$SSL_TRUST_BASE64" ]; then \
      TS=/opt/payara/appserver/glassfish/domains/domain1/config/cacerts.p12; \
      echo "truststore import: running as $(id -un)"; \
      ls -l "$TS" || { echo "ERROR: truststore $TS not found"; exit 1; }; \
      echo "$SSL_TRUST_BASE64" | base64 -d > /tmp/extra-ca-bundle.pem \
        || { echo "ERROR: SSL_TRUST_BASE64 is not valid base64"; exit 1; }; \
      COUNT=$(grep -c 'BEGIN CERTIFICATE' /tmp/extra-ca-bundle.pem); \
      echo "truststore import: bundle has $COUNT PEM certificate(s)"; \
      [ "$COUNT" -gt 0 ] || { echo "ERROR: no PEM certificates found in SSL_TRUST_BASE64 (are the .cer files PEM text?)"; exit 1; }; \
      awk '/BEGIN CERTIFICATE/{n++} n>0{print > ("/tmp/extra-ca-" n ".pem")}' /tmp/extra-ca-bundle.pem; \
      for f in /tmp/extra-ca-[0-9]*.pem; do \
        N=$(basename "$f" .pem | sed 's/extra-ca-//'); \
        echo "truststore import: importing certificate $N"; \
        keytool -importcert -noprompt -trustcacerts \
          -alias "extra-ca-$N" -file "$f" \
          -keystore "$TS" -storetype PKCS12 -storepass changeit \
          || { echo "ERROR: keytool failed importing certificate $N"; exit 1; }; \
      done; \
      rm -f /tmp/extra-ca-bundle.pem /tmp/extra-ca-*.pem; \
    fi

COPY --from=build-stage /home/gis/GIS-ear/target/GIS-ear.ear $DEPLOY_DIR
COPY gis/pre-boot-commands.asadmin $PREBOOT_COMMANDS
COPY gis/postgresql-42.7.14.jar /opt/payara/appserver/glassfish/domains/domain1/lib
