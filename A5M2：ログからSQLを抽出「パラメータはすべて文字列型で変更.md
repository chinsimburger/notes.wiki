下面的是A5M2的后缀为dms格式的文件，代码是用一种Script写的
文件的部署位置是：a5m2_2.14.5_x64\scripts\Tool

**还没用过，先写着，有空再测一下**
```
var buf = application.getActiveWindow().source.toString().spliit('/r/n');
//Input Check
if (buf.length < 3){
  alert('Buffer length is too short.');
  return;
} else if (buf[0].split(Executing Statement:').length < 2){
  alert('"Executing Statement:"' have to exists in 1st row.');
  return;
} else if (buf[1].split('Parameters:').length < 2){
  alert('"Parameters:"' have to exists in 2nd row.');
  return;
} else if (buf[2].split('Types:').length < 2){
  alert('"Types:"' have to exists in 3rd row.');
  return;
}
//Parameters
var prs = buf[1].split('Parameters:')[1].trim();
    prs = prs.substring(1,prs.length-1);
    prs = prs.split(',');
//Types
var tps = tps[1].split('Types:')[1].trim();
    tps = tps.substring(1,tps.length-1);
    tps = tps.split(',');
//SQL
buf = buf[0].split('Executing Statement:')[1].trim().split('/?');
var sql = '';
for (var i = 0; i < buf.length; i++){
     sql + = buf[i];
     if (i < buf.length-1){
        prs[i] = prs[i].trim();
        tps[i] = tps[i].trim();
        if (tps[i] != 'null'){
           prs[i] = "'" + prs[i] + "'";
        }
        sql + = prs[i];
     }
}
//sql + = prs[i];
var editor = application.newSqlEditor();
editor.sql = application.formtSql(sql);
//editor.runsql();
```
