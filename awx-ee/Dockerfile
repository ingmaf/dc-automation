FROM quay.io/ansible/awx-ee:latest

USER root

COPY collections/requirements.yml /tmp/requirements.yml

RUN mkdir -p /usr/share/ansible/collections \
    && ansible-galaxy collection install -r /tmp/requirements.yml -p /usr/share/ansible/collections \
    && chmod -R 755 /usr/share/ansible/collections \
    && rm -f /tmp/requirements.yml

ENV ANSIBLE_COLLECTIONS_PATH=/usr/share/ansible/collections
ENV ANSIBLE_FORCE_COLOR=1

USER 1000
WORKDIR /workspace

CMD ["sleep", "infinity"]
