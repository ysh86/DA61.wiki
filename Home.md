Welcome to the DA61 wiki!

DA61
==================================
```bash
$ git diff
diff --git a/DA61700.c b/DA61700.c
index b7ba966..253c121 100644
--- a/DA61700.c
+++ b/DA61700.c
@@ -3347,7 +3347,7 @@ unsigned long sts;
 #if FORDOS
                if ( sscanf( &buff[2] , "%Lx" , &sts ) == EOF ) return ILLOPR;
 #else
-               if ( sscanf( &buff[2] , "%x" , &sts ) == EOF ) return ILLOPR;
+               if ( sscanf( &buff[2] , "%lx" , &sts ) == EOF ) return ILLOPR;
 #endif
                /* 範囲オーバーである */
                if ( sts >= 65536 ) return OFLOW;
@@ -3364,7 +3364,7 @@ unsigned long sts;
 #if FORDOS
        if ( sscanf( buff , "%Ld" , &sts ) == EOF ) return ILLOPR;
 #else
-       if ( sscanf( buff , "%d" , &sts ) == EOF ) return ILLOPR;
+       if ( sscanf( buff , "%ld" , &sts ) == EOF ) return ILLOPR;
 #endif
 
        /* 範囲オーバーである */
$ cc -o DA61 -std=c99 DA61700.c
$ ./DA61 VX-4.bin /NC /NTAB /s /d /adr 0x2000 0x2000
$ ./DA61 FX-870P.bin /NC /NTAB /s /d /adr 0x2000 0x2000
$ ls
FX-870P.bin	FX-870P.lst	VX-4.bin	VX-4.lst
```


HD61
==================================
```bash
$ git diff
diff --git a/hd61700.c b/hd61700.c
index fe7b581..4ecc8f2 100644
--- a/hd61700.c
+++ b/hd61700.c
@@ -3341,7 +3341,7 @@ unsigned long sts;
 #if __FORDOS
                if ( sscanf( &buff[2] , "%Lx" , &sts ) == EOF ) return ILLOPR;
 #else
-               if ( sscanf( &buff[2] , "%x" , &sts ) == EOF ) return ILLOPR;
+               if ( sscanf( &buff[2] , "%lx" , &sts ) == EOF ) return ILLOPR;
 #endif
                /* 範囲オーバーである */
                if ( sts >= IM16bit ) return OFLOW;
@@ -3358,7 +3358,7 @@ unsigned long sts;
 #if __FORDOS
        if ( sscanf( buff , "%Ld" , &sts ) == EOF ) return ILLOPR;
 #else
-       if ( sscanf( buff , "%d" , &sts ) == EOF ) return ILLOPR;
+       if ( sscanf( buff , "%ld" , &sts ) == EOF ) return ILLOPR;
 #endif
        /* 範囲オーバーである */
        if ( sts >= IM16bit ) return OFLOW;
$ cc -o HD61 -std=c99 hd61700.c
$ ./HD61 FX-870P.s DAT205D=0x205D DAT2A22=0x2A20 /r
```
