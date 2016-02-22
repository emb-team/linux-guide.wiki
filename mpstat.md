mpstat
mpstat #secs #times

mpstat -P ALL #secs #times
 可以查看每个核的状态。

如果没有#times这个参数
则vmstat/mpstat/iostat就会不停刷新，除非Ctrl + C退出。