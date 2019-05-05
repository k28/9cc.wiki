
# 開発環境

* macOS(10.14)でDockerにてUbuntu 18.04で開発

## Docker環境構築の注意点
Dockerを起動する際に、オプションを指定しないとデバッグできません。
```
$ docker run -it --cap-add=SYS_PTRACE --security-opt seccomp=unconfined <リポジトリ名> /bin/bash
```

