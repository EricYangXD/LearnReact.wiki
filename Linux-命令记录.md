# 记录一些命令行

## 打包/解压 & 加密打包/解密解压

- 注意修改file/folder为实际的文件或文件夹名称

- 1.打包
`tar -zcvf root.tar.gz *`
`tar -zcvf /path/to/file.tar.gz file`

- 2.解压
`tar -xzvf /path/to/file.tar.gz /path/to`
`tar -zxvf root.tar.gz`

- 3.加密打包
`tar -czvf - your-file | openssl des3 -salt -k your-password -out /path/to/file.tar.gz`

- 4.解密解压
`openssl des3 -d -k your-password -salt -in /path/to/file.tar.gz | tar xzf -`