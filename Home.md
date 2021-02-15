Welcome to the DA61 wiki!

DA61
==================================
```bash
$ git diff
diff --git a/DA61700.c b/DA61700.c
index b7ba966..1a3a457 100644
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
$ cc -o DA61 -std=c99 DA61700.c
$ ./DA61 VX-4.bin /NC /NTAB /s /d /adr 0x2000 0x2000
$ ./DA61 FX-870P.bin /NC /NTAB /s /d /adr 0x2000 0x2000
$ ls
FX-870P.bin	FX-870P.lst	VX-4.bin	VX-4.lst
```