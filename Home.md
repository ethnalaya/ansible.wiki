First time you have to let your ssh keys updated with control master keys

`ansible-playbook -i environments/localvms site.yml --user=rajeshj --ask-pass --ask-become-pass -vv -extra_args=" group_name=rajeshj user_name=rajeshj home_dir=/home/rajeshj" --tags "remote-ssh"`