FROM ubuntu:noble
ARG POSTFIX_UID=4005
ARG POSTFIX_GID=4005
ARG DOVECOT_UID=4006
ARG DOVECOT_GID=4006
ARG VMAIL_UID=4007
ARG VMAIL_GID=4007
RUN apt-get update && apt-get upgrade -qy && \
    apt-get install -qy \
    dovecot-core \
    dovecot-imapd \
    dovecot-pop3d \
    dovecot-lmtpd \
    dovecot-sieve \
    dovecot-managesieved \
    dovecot-ldap \
    dovecot-antispam

RUN groupadd -g ${VMAIL_GID} vmail && \
    useradd -u $VMAIL_UID -g vmail -s /bin/false vmail && \
    mkdir /mail && \
    chown -R vmail:vmail /mail

RUN groupadd postfix -g $POSTFIX_GID && \
    useradd postfix -u ${POSTFIX_UID} -g postfix -s /bin/false && \
    gpasswd -a mail postfix

RUN groupmod dovecot -g ${DOVECOT_GID} && \
    usermod dovecot -u $DOVECOT_UID -g $DOVECOT_GID -s /bin/false

CMD [ "/usr/sbin/dovecot", "-F" ]
