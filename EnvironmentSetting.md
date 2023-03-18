# Versions

-   Python3.8
-

# Install Python Packages

## Install Pip

아래 명령어로 설치

```
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip
```

아래 명령어로 설치 확인

```
pip3 --version
```

## Install Virtualenv

아래 명령어로 설치

```
sudo pip3 install virtualenv virtualenvwrapper
```

아래 두줄을 ~/.zshrc (bash shell이면 ~/.bashrc)에 추가

```
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
source /usr/local/bin/virtualenvwrapper.sh
```

아래 명령어로 수정된 사항 적용

```
source ~/.zshrc (z shell)
source ~/.bashrc (bash shell)
```
