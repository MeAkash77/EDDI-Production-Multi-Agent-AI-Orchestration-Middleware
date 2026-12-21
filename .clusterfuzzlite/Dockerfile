FROM gcr.io/oss-fuzz-base/base-builder-jvm@sha256:d12a3d79b85cb6b75c728cb2af79ff8da963ed31155ce87771751b1caea3961c

# No Maven or JDK 25 needed — build.sh compiles only the 3 vendored
# utility classes with javac. JDK version is auto-detected (17 or 21).

COPY . $SRC/project
WORKDIR $SRC/project
COPY .clusterfuzzlite/build.sh $SRC/
