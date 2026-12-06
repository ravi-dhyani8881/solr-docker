FROM solr:9.8.1


USER root
# Set your custom Solr home
ENV SOLR_HOME=/data/8dc2c655-3867-4a88-8ffc-6e79db6073cb/dcaf590a-b598-4adb-bf31-eb0ea855f6ea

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
