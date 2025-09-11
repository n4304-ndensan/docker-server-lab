FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y openssh-server openssh-client && \
    mkdir /var/run/sshd

ENV SFTP_USER=myuser

RUN useradd -m -s /bin/bash $SFTP_USER && \
    mkdir -p /home/$SFTP_USER/.ssh && \
    chmod 700 /home/$SFTP_USER/.ssh

COPY id_rsa.pub /home/$SFTP_USER/.ssh/authorized_keys

COPY testfiles/ /home/${SFTP_USER}/

RUN chown -R ${SFTP_USER}:${SFTP_USER} /home/${SFTP_USER}/.ssh && \
    chmod 600 /home/${SFTP_USER}/.ssh/authorized_keys && \
    chown -R ${SFTP_USER}:${SFTP_USER} /home/${SFTP_USER} && \
    chmod 700 /home/${SFTP_USER}

RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config && \
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config && \
    echo "PubkeyAuthentication yes" >> /etc/ssh/sshd_config && \
    echo "AuthorizedKeysFile .ssh/authorized_keys" >> /etc/ssh/sshd_config

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
