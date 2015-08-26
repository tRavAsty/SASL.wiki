libgsasl是GNU开发的一个C语言第三方库。它的机制种类要比JAVA的API多，包含ANONYMOUS, CRAM-MD5, DIGEST-MD5, EXTERNAL, GS2-KRB5, GSSAPI, LOGIN, NTLM, PLAIN, SCRAM-SHA-1, SCRAM-SHA-1-PLUS, SAML20, OPENID20, and SECURID 机制

由于是GNU编写的第三方库，libgsasl需要自己安装，网址在[这里](ftp://ftp.gnu.org/gnu/gsasl/),linux系统解压最新版本就好了，里面还会附带例程，对于了解libgsasl的使用很有帮助
###ligsasl在linux下的安装

linux下的命令操作安装libgsasl
```C
     $ wget -q ftp://ftp.gnu.org/gnu/gsasl/gsasl-1.8.0.tar.gz
     $ tar xfz gsasl-1.8.0.tar.gz
     $ cd gsasl-1.8.0/
     $ ./configure
     ...
     $ make
     ...
     $ make install
     ...
```
注意，make install命令默认是安装在/usr/local下的，所以不是编译器链接的默认路径，编译会找不到libgsasl库。有两个方法，一个是改变/etc/ld.so.conf ldconfig PKG_CONFIG_PATH，具体操作和解释看[这里](http://www.linuxeden.com/forum/viewthread.php?tid=164524&extra=&page=1)；另一个是在配置的时候执行./configure --prefix=/usr，把库安装在/usr目录下。如果是自己用gcc编译文件需要加上-lgsasl选项。我通常图简单选第二种= =

###编写程序

__包含头文件__
所有要用到libgsasl的程序都需要包含<gsasl.h>库，具体如下
```C
#include <gsasl.h>
```
由于C语言是面向过程的，所以定义Gsasl *ctx为gsasl认证的工作环境，环境的初始化需要用到gsasl_init (&ctx)函数，这个函数会返回一个整形常量值，用rc表示。rc会返回两种值，一个是成功的消息GSASL_OK，失败则返回GSASL_MALLOC_ERROR
经常使用的代码片段像这样
```C
     int
     main (int argc, char *argv[])
     {
       Gsasl *ctx = NULL;
       int rc;
     ...
       rc = gsasl_init (&ctx);
       if (rc != GSASL_OK)
         {
           printf ("SASL initialization failure (%d): %s\n",
                   rc, gsasl_strerror (rc));
           return 1;
         }
     ...
```
GSASL 只是一个进程级别的环境，libgsasl提供线程级别的环境，使得开销更小。线程级别的实现就是Gsasl_session *session。这个session必须有确定的机制以及相应机制的属性，机制类别和属性会在后文提到。
一个session的例子
```C
void client (Gsasl *ctx)
     {
       Gsasl_session *session;
       const char *mech = "PLAIN";
       int rc;
     
       /* Create new authentication session. */
       if ((rc = gsasl_client_start (ctx, mech, &session)) != GSASL_OK)
         {
           printf ("Cannot initialize client (%d): %s\n",
                   rc, gsasl_strerror (rc));
           return;
         }
     
       /* Set username and password in session handle.  This info will be
          lost when this session is deallocated below.  */
       gsasl_property_set (session, GSASL_AUTHID, "jas");
       gsasl_property_set (session, GSASL_PASSWORD, "secret");//到这一步，PLAIN机制所需要的session环境就已经配置好
       
       /* Do it. */
       client_authenticate (session);
     
       /* Cleanup. */
       gsasl_finish (session);
     }
```

配置好session之后，如何进行认证的步骤呢？其实，认证步骤根据是否客户端优先以及认证机制都有关系。基本上所有机制的第一条消息都可以由或者服务器或者客户端发起。只不过由于GSASL是认证客户端身份的协议框架，所以服务器发送的是挑战，客户端发送的是应答或者请求挑战，有时，由于客户端第一条消息的固定，所以客户端直接发送第一条默认挑战的应答来节省开销。(例如，先发送自己的用户名)

客户端和服务器的认证基本上都靠```int gsasl_step64 (Gsasl_session * sctx, const char * b64input, char ** b64output)```来实现，这个函数是面向过程的，因此需要通过有具体机制的GSasl_session来判断对输入(也许是挑战，也许是应答)的处理。输出的是一个字节数组。输入和输出都需要用BASE64编码表示。这比直接传输明文有着更好的容错性。函数的返回值是一个整形常量，有两个非错结果，一个是GSASL_OK，表示认证成功，一个是GSASL_NEEDS_MORE表示需要更多信息，这通过服务器和客户端的交互来完成。如果出错，则返回错误数字(gsasl_step也可以实现类似功能)

一个典型的例子如下
```C
     void client_authenticate (Gsasl_session * session)
     {//这个函数实现的是一个由服务器先发送消息的机制
       char buf[BUFSIZ] = "";
       char *p;
       int rc;
     
       /* This loop mimics a protocol where the server sends data
          first. */
     
       do
         {
           printf ("Input base64 encoded data from server:\n");
           fgets (buf, sizeof (buf) - 1, stdin);
           if (buf[strlen (buf) - 1] == '\n')
             buf[strlen (buf) - 1] = '\0';
     
           rc = gsasl_step64 (session, buf, &p);
     
           if (rc == GSASL_NEEDS_MORE || rc == GSASL_OK)
             {
               printf ("Output:\n%s\n", p);
               free (p);
             }
         }
       while (rc == GSASL_NEEDS_MORE);
     
       printf ("\n");
     
       if (rc != GSASL_OK)
         {
           printf ("Authentication error (%d): %s\n",
                   rc, gsasl_strerror (rc));
           return;
         }
     
       /* The client is done.  Here you would typically check if the
          server let the client in.  If not, you could try again. */
     
       printf ("If server accepted us, we're done.\n");
     }
```

###选择一个机制
libgsasl里面有一个函数```int gsasl_server_mechlist (Gsasl * ctx, char ** out)```返回服务器所支持的机制名称，用空格分开。同样有一个对应的```int gsasl_client_mechlist (Gsasl * ctx, char ** out)```返回客户端所支持的机制名称。服务器和客户端的机制可能不包含全部libgsasl库所支持的机制，出于安全的考虑。
当然libgsasl库有专门为了安全考虑而建议使用的机制的函数。```int gsasl_client_support_p (Gsasl * ctx, const char * name)```和 ```int gsasl_server_support_p (Gsasl * ctx, const char * name)```来提供对name名称里的机制的建议。name同样是用空格区分的机制名称。安装了libgsasl库以后，进入解压的gsasl文件夹，再进入examples文件夹，可以运行具体的例子。代码如下

```
cd exmaples
make client-mech
./client-mech
```

然后输入机制名称即可

###使用回掉

之前使用PLAIN机制的时候，用户名和密码是通过硬编码嵌入程序中的，不立于程序的模块化和耦合。这个时候就可以采用回掉来使得程序更具通用性。C语言可以传递函数，所以回掉的编写方法我感觉要比JAVA更简洁。回掉会根据属性要求来实现对应的回应，属性和机制的选取有关。像PLAIN机制当然最必不可少的就是用户名和密码啦
回掉编写的例子
```C
     int callback (Gsasl * ctx, Gsasl_session * sctx, Gsasl_property prop)
     {
       char buf[BUFSIZ] = "";
       int rc = GSASL_NO_CALLBACK;
     
       /* Get user info from user. */
     
       printf ("Callback invoked, for property %d.\n", prop);
     
       switch (prop)
         {
         case GSASL_PASSCODE:
           printf ("Enter passcode:\n");
           fgets (buf, sizeof (buf) - 1, stdin);
           buf[strlen (buf) - 1] = '\0';
     
           gsasl_property_set (sctx, GSASL_PASSCODE, buf);
           rc = GSASL_OK;
           break;
     
         case GSASL_AUTHID:
           printf ("Enter username:\n");
           fgets (buf, sizeof (buf) - 1, stdin);
           buf[strlen (buf) - 1] = '\0';
     
           gsasl_property_set (sctx, GSASL_AUTHID, buf);
           rc = GSASL_OK;
           break;
     
         default:
           printf ("Unknown property!  Don't worry.\n");
           break;
         }
     
       return rc;
     }
```
使用```gsasl_callback_set (ctx, callback)```的方法在上下文中嵌入回掉

GSASL认证结束后记得要用 ```gsasl_done (ctx)```来清理内存空间哦

###机制以及它的属性

想到机制就头疼= =
