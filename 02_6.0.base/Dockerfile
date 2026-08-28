FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/redis:6.0
LABEL description="基于官方6.0基础镜像扩展的业务镜像"

COPY redis.conf /etc/redis/redis.conf
RUN chmod -R a+wr /etc/redis/redis.conf
CMD [ "redis-server", "/etc/redis/redis.conf" ]
# notes: 该镜像是公开镜像-不得存放任何敏感信息
