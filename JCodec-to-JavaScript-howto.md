You can compile and run jcodec in javascript environments.
Be prepared it's an involved process.

this page is proof concept for in-browser decode http://jcodec.org/jsdemo/

## Requirements

1. You need stjs 3.5.0 with primitives and arrays support https://github.com/st-js/st-js/releases/tag/stjs-3.5.0
2. jslang - stjs version of java standard library classes https://github.com/zhuker/jslang/tree/node-jslang
3. node 9+ (i test on node 9)
4. java 8
5. maven 3+

## howto

1. compile stjs with typed arrays support
```
# git clone https://github.com/zhuker/st-js.git
# cd st-js
# git checkout typed-arrays
# env JAVA8_HOME=`jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty("java.home"));' | sed 's/jre$//' ` mvn clean install
```


2. checkout jslang `node-jslang` branch
```
# git clone https://github.com/zhuker/jslang.git
# cd jslang
# git checkout node-jslang
```

3. checkout jcodec stjs5 branch
```
# git clone https://github.com/jcodec/jcodec.git
# cd jcodec
# git checkout stjs5
```  

4. modify jcodec and jslang code 
```
# cd jcodec
# node stjs/hack.js
# cd jslang
# node jcodec/hack.js
```

5. use eclipse to fix jslang and jcodec
[![howto compile jcodec to javascript
](http://img.youtube.com/vi/HOjSHKHFlZw/0.jpg)](http://www.youtube.com/watch?v=HOjSHKHFlZw "howto compile jcodec to javascript
")

6. run decoder test
```
# cd jcodec
# sh stjs/mktest.sh > decodertest.js
# node decodertest.js
```

## DONE

you should see something like this:

```
warming up 28/30
warming up 29/30
warming up 30/30
benchmarking 1/15
797 fps
benchmarking 2/15
788 fps
benchmarking 3/15
777 fps
```

CONGRATS you are running jcodec in javascript mode!
🎂 