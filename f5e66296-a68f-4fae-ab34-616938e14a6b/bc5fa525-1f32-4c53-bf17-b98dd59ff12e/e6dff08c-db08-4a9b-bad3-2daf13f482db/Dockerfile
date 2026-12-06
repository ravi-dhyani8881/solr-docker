FROM solr:9.8.1


USER root
# Set your custom Solr home
ENV SOLR_HOME=/data/e6dff08c-db08-4a9b-bad3-2daf13f482db/01a49cff-0bf5-4ef8-8b62-696169631510

COPY --chown=solr:solr scripts /opt/docker-solr/scripts
COPY --chown=solr:solr common /var/solr/data/common
RUN mkdir -p /var/solr/move/common
    
    RUN chmod -R 0777 /var/solr/data && \
    chmod -R 0777 /var/solr/move && \
    chmod -R +x /opt/docker-solr/scripts
    
VOLUME /var/solr
EXPOSE 8983
WORKDIR /opt/solr
USER $SOLR_UID

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["solr-foreground"]
