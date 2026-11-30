FROM gcr.io/oss-fuzz-base/base-builder-jvm@sha256:d72ff07bbaee712c847058889209a2f7abdb9caf5c10ceafedf8f61eda94abcc

# No Maven or JDK 25 needed — build.sh compiles only the 3 vendored
# utility classes with javac. JDK version is auto-detected (17 or 21).

COPY . $SRC/project
WORKDIR $SRC/project
COPY .clusterfuzzlite/build.sh $SRC/
