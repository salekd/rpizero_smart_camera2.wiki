### Increase swap memory

Increase the swap memory size in /etc/dphys-swapfile

```
CONF_SWAPSIZE=2048
```

```
free -h
sudo dd if=/dev/zero of=/var/swap.img bs=1024k count=1000
sudo mkswap /var/swap.img
sudo swapon /var/swap.img
free -h
```

After compilation, you may remove the swap memory.

```
sudo swapoff /var/swap.img
sudo rm /var/swap.img
```



***
### Build Bazel

https://bazel.build/

```
sudo apt-get update && sudo apt-get install oracle-java8-jdk
java -version
```

https://github.com/samjabrahams/tensorflow-on-raspberry-pi/blob/master/GUIDE.md