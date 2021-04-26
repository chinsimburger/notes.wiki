excel有时候会有很多建立好的名称，但是无法显示了，删也无法删除。
可以借助下面这个小方法来删除。

```
Sub DeleteHiddenNames()
Dim n As Name
Dim count As Integer

For Each n In ActiveWorkbook.Names
  If Not n.visible Then
     n.Delete
count = count + 1
End If
Next n
MsgBox count & "hidden names were deleted."
End Sub
```