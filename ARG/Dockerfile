ARG VERSION
FROM almalinux:${VERSION:-10}
ARG COURSE="DOCKER" \
    TRAINER="Sridhar"
ENV COURSE=${COURSE}
RUN echo "Trainer: ${TRAINER}, Course: ${COURSE}, Version: ${VERSION}"
CMD ["sleep", "1000"]