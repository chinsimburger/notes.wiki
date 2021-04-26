bat文件的代码如下

变成unicode.bat
```
"I:\java\bin\native2ascii.exe" %1 %1.out.txt
```

变成正常.bat
```
"I:\java\bin\native2ascii.exe" -reverse %1 %1.out.txt
```

文件信息.bat
```
@echo off
for %%i in (%*) do ( 
	echo 文件全路径：	%%i
	echo 文件全路径：	%1
	echo 短路径名：	%~s1
	echo 盘符+路径： 	%~dp1
	echo 盘符： 		%~d1
	echo 路径： 		%~p1
	echo 文件+后缀名：	%~nx1
	echo 文件名：	%~n1
	echo 后缀名：	%~x1
	echo 文件属性：	%~a1
	echo 日期/时间：	%~t1
	echo 文件大小：	%~z1
)
pause
```