#FROM registry.redhat.io/devspaces/udi-rhel9:latest
FROM quay.io/devfile/universal-developer-image:ubi9-latest

USER 0

RUN printf "[google-cloud-cli]\n\
name=Google Cloud CLI\n\
baseurl=https://packages.cloud.google.com/yum/repos/cloud-sdk-el9-x86_64\n\
enabled=1\n\
gpgcheck=1\n\
repo_gpgcheck=0\n\
gpgkey=https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg\n" \
>> /etc/yum.repos.d/google-cloud-sdk.repo

RUN dnf install -y \
    libxcrypt-compat \
    google-cloud-cli \
 && dnf clean all

USER 10001
