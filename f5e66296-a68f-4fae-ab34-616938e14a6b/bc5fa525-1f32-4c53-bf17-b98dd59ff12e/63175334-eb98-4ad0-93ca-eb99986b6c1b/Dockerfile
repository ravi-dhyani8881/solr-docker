FROM solr:9.8.1


USER root
# Set your custom Solr home
ENV SOLR_HOME=/data/63175334-eb98-4ad0-93ca-eb99986b6c1b/3df98dc9-7991-4270-9474-946cde0f97eb

COPY --chown=solr:solr scripts /opt/docker-solr/scripts
COPY --chown=solr:solr Content /var/solr/data/Content
RUN mkdir -p /var/solr/move/Content
COPY --chown=solr:solr User /var/solr/data/User
RUN mkdir -p /var/solr/move/User
COPY --chown=solr:solr Reviews /var/solr/data/Reviews
RUN mkdir -p /var/solr/move/Reviews
COPY --chown=solr:solr LIKE /var/solr/data/LIKE
RUN mkdir -p /var/solr/move/LIKE
COPY --chown=solr:solr Dislike /var/solr/data/Dislike
RUN mkdir -p /var/solr/move/Dislike
COPY --chown=solr:solr Mark_helpfull /var/solr/data/Mark_helpfull
RUN mkdir -p /var/solr/move/Mark_helpfull
COPY --chown=solr:solr Reply /var/solr/data/Reply
RUN mkdir -p /var/solr/move/Reply
    
    RUN chmod -R 0777 /var/solr/data && \
    chmod -R 0777 /var/solr/move && \
    chmod -R +x /opt/docker-solr/scripts
    
VOLUME /var/solr
EXPOSE 8983
WORKDIR /opt/solr
USER $SOLR_UID

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["solr-foreground"]
