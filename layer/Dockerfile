FROM public.ecr.aws/sam/build-python3.11

RUN mkdir -p /opt
WORKDIR /tmp

#
# tools
#

RUN yum update -y \
    && yum install -y zip unzip wget tar gzip

#
# aws cli
#

COPY requirements.txt ./
RUN python -m pip install -r requirements.txt -t /opt/awscli

#
# Add the LICENSE file
#

COPY LICENSE /opt/awscli/LICENSE

#
# organize for self-contained usage
#

RUN mv /opt/awscli/bin/aws /opt/awscli

#
# cleanup
#

RUN rm -rf \
    /opt/awscli/pip* \
    /opt/awscli/setuptools* \
    && cd /opt/awscli/awscli/examples \
    && ls | grep -v "global_options.rst" | xargs rm -rf

#
# compress the botocore models like the botocore package does,
# to keep the layer small (botocore loads .json.gz models)
#

RUN find /opt/awscli -path '*/botocore/data/*' \
    \( -name 'service-2.json' -o -name 'endpoint-rule-set-1.json' \) \
    -exec gzip -9 {} +

#
# Test that the CLI works
#

RUN yum install -y groff
RUN /opt/awscli/aws help
RUN /opt/awscli/aws eks help > /dev/null

#
# create the bundle
#

RUN cd /opt \
    && zip --symlinks -r ../layer.zip * \
    && echo "/layer.zip is ready" \
    && ls -alh /layer.zip;

WORKDIR /
ENTRYPOINT [ "/bin/bash" ]
