1、创建会话：tmux new -s nnunet_pp

2、进入会话：tmux attach -t nnunet_pp

3、查看会话：tmux ls

4、退出会话：Ctrl + B 然后按 D

5、删除会话：tmux kill-session -t nnunet_pp

6、启动滚轮：tmux set-option -g mouse o