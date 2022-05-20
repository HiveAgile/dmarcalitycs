FROM pypy:latest

ARG IMAPSERVER
ENV IMAPSERVER=${IMAPSERVER}

ARG ACCOUNT
ENV ACCOUNT=${ACCOUNT}

ARG PASSWORD
ENV PASSWORD=${PASSWORD}



RUN apt-get update \
    && apt-get install -y libxml2-dev libxslt-dev python-dev \
    && pip install parsedmarc \
    && rm -rf /root/.cache/ \
    && rm -rf /var/lib/{apt,dpkg}

RUN echo "\
[general] \n\
save_aggregate = True \n\
save_forensic = True \n\
\n\
[imap] \n\
host = ${IMAPSERVER} \n\
user = ${ACCOUNT} \n\
password = ${PASSWORD} \n\
watch = True \n\
\n\
[elasticsearch] \n\
hosts = elasticsearch:9200 \n\
ssl = False \
" > /etc/parsedmarc.ini

CMD ["parsedmarc"]
