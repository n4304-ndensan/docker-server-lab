FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y vsftpd

ENV FTP_USER=ftpuser
ENV FTP_PASS=ftppass

RUN useradd -m $FTP_USER && echo "$FTP_USER:$FTP_PASS" | chpasswd

COPY vsftpd.conf /etc/vsftpd.conf

RUN chown -R ${FTP_USER}:${FTP_USER} /home/${FTP_USER}/

RUN mkdir -p /var/run/vsftpd/empty && \
    chmod 755 /var/run/vsftpd/empty && \
    chown root:root /var/run/vsftpd/empty

COPY testfiles/ /home/${FTP_USER}/

EXPOSE 21 21000-21010
CMD ["/usr/sbin/vsftpd", "/etc/vsftpd.conf"]
