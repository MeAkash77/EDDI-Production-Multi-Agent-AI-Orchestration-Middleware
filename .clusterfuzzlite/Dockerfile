FROM gcr.io/oss-fuzz-base/base-builder-jvm@sha256:116354cde87292709f294b38d43e3de3218852884a209d112155c61b846005e4

# No Maven or JDK 25 needed — build.sh compiles only the 3 vendored
# utility classes with javac. JDK version is auto-detected (17 or 21).

COPY . $SRC/project
WORKDIR $SRC/project
COPY .clusterfuzzlite/build.sh $SRC/
