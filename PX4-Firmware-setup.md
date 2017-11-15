`git clone https://github.com/PX4/Firmware.git` 

or `git clone -b stable https://github.com/PX4/Firmware.git`

or `git clone -b v1.6.5 https://github.com/PX4/Firmware.git`

cd Firmware

git submodule init

git submodule update --recursive

make px4fmu-v2_default

make px4fmu-v2_default upload


***

```
|diff --git NuttX/nuttx/include/signal.h NuttX/nuttx/include/signal.h
|index bd8ee9f..7ee242a 100644
|--- NuttX/nuttx/include/signal.h
|+++ NuttX/nuttx/include/signal.h
```

`make submodulesclean`

`make distclean`