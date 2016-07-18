Each task defines the actions to be taken and at which time. The options are as 
follows.

## `target` (required)

Specify the machine to connect to.


## `timing` (required)

Specify when to execute the task. This is in the format `AhBmCs` for `A` hours, 
`B` minutes and `C` seconds. Any of those can be omitted. The time is counted 
from the beginning of the scenario. Additionally, a `+` can be prepended to 
start counting the time from the beginning of the previous task. Remember that 
the order of the tasks is decided in the `[Scenario]` section.


## `actions`

Which commands to execute. These are shell commands (powershell in windows' 
case). Several commands can be executed in succession like this:

```ini
actions = cmd1
          cmd2
```

However, their context are independents. Use semicolons to chain context 
dependent commands.


## `files`

List of files to be transferred before the execution of the tasks. Several can 
be listed by indenting new lines. They can be renamed by using a `->`.

```ini
files = file1
        host_file2 -> guest_file3
```


## `artifacts`

List of files to transfer back from the VM after the tasks execute. Several can 
be listed by indenting new lines. They can be renamed by using a `->`.

```ini
artifacts = file1
            guest_file2 -> host_file3
```

