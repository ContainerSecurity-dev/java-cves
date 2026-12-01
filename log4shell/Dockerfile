# Intentionally vulnerable sample for CVE-2021-44228 (Log4Shell).
# Keep the vulnerable Log4j version explicit so image SBOM scanners can find it.
FROM eclipse-temurin:11-jre-jammy

ADD https://repo.maven.apache.org/maven2/org/apache/logging/log4j/log4j-api/2.14.1/log4j-api-2.14.1.jar /opt/log4j/log4j-api-2.14.1.jar
ADD https://repo.maven.apache.org/maven2/org/apache/logging/log4j/log4j-core/2.14.1/log4j-core-2.14.1.jar /opt/log4j/log4j-core-2.14.1.jar
