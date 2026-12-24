FROM solr:9.8.1


USER root
# Set your custom Solr home
ENV SOLR_HOME=/data/7a04345b-dc7f-41db-adfd-ed1d4916314d/df060987-1f1a-4e86-9faa-33dc19428956

COPY --chown=solr:solr scripts /opt/docker-solr/scripts
COPY --chown=solr:solr content /var/solr/data/content
RUN mkdir -p /var/solr/move/content
COPY --chown=solr:solr user /var/solr/data/user
RUN mkdir -p /var/solr/move/user
COPY --chown=solr:solr review /var/solr/data/review
RUN mkdir -p /var/solr/move/review
COPY --chown=solr:solr like /var/solr/data/like
RUN mkdir -p /var/solr/move/like
COPY --chown=solr:solr helpfull /var/solr/data/helpfull
RUN mkdir -p /var/solr/move/helpfull
COPY --chown=solr:solr dislike /var/solr/data/dislike
RUN mkdir -p /var/solr/move/dislike
COPY --chown=solr:solr reply /var/solr/data/reply
RUN mkdir -p /var/solr/move/reply
COPY --chown=solr:solr ravi /var/solr/data/ravi
RUN mkdir -p /var/solr/move/ravi
    
    RUN chmod -R 0777 /var/solr/data && \
    chmod -R 0777 /var/solr/move && \
    chmod -R +x /opt/docker-solr/scripts
    
VOLUME /var/solr
EXPOSE 8983
WORKDIR /opt/solr
USER $SOLR_UID

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["solr-foreground"]
