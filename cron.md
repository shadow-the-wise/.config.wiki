The crontab command allows you to install, [view](https://linuxize.com/post/how-to-list-cron-jobs-in-linux/) , or open a crontab file for editing:

- `crontab -e` - Edit crontab file, or create one if it doesn’t already exist.
- `crontab -l` - Display crontab file contents.
- `crontab -r` - Remove your current crontab file.
- `crontab -i` - Remove your current crontab file with a prompt before removal.
- `crontab -u <username>` - Edit other user crontab file. This option requires system administrator privileges.

## Crontab Syntax and Operators 

Each line in the user crontab file contains six fields separated by a space followed by the command to be run.

    * * * * * command(s)
    - - - - -
    | | | | |
    | | | | ----- Day of week (0 - 7) (Sunday=0 or 7)
    | | | ------- Month (1 - 12)
    | | --------- Day of month (1 - 31)
    | ----------- Hour (0 - 23)
    ------------- Minute (0 - 59)


The first five fields may contain one or more values, separated by a comma or a range of values separated by a hyphen.

- (*) The asterisk operator means any value or always. If you have the asterisk symbol in the Hour field, it means the task will be performed each hour.

- (,)  The comma operator allows you to specify a list of values for repetition. For example, if you have 1,3,5 in the Hour field, the task will run at 1 am, 3 am and 5 am.

- (-) The hyphen operator allows you to specify a range of values. If you have 1-5 in the Day of week field, the task will run every weekday (From Monday to Friday).

- (/) The slash operator allows you to specify values that will be repeated over a certain interval between them. For example, if you have */4 in the Hour field, it means the action will be performed every four hours. It is same as specifying 0,4,8,12,16,20. Instead of asterisk before the slash operator, you can also use a range of values, 1-30/10 means the same as 1,11,21.