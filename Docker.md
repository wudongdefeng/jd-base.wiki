docker run -dit \
-v /jd-base/jd/config:/jd/config `# 配置保存目录，冒号左边请修改为你想存放的路径` \
-v /jd-base/jd/log:/jd/log `# 日志保存目录，冒号左边请修改为你想存放的路径` \
-p 5678:5678 \
--name jd \
--hostname jd \
--restart always \
wudongdefeng/jd-base:github