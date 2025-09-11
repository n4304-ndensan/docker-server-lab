FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y samba && \
    mkdir -p /srv/samba/share && chmod -R 0777 /srv/samba/share

ENV SMB_USER=smbuser
ENV SMB_PASS=smbpass

RUN useradd -M $SMB_USER && \
    yes $SMB_PASS | smbpasswd -a -s $SMB_USER

COPY smb.conf /etc/samba/smb.conf
COPY testfiles/ /srv/samba/share/

EXPOSE 445 139
CMD ["smbd", "-F", "--no-process-group"]
