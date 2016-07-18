The scenario defines the list of tasks which will be executed. It can also 
define a maximum duration. Here are the options:

## `tasks` (required)

Comma separated list of tasks to execute. The order is important as the tasks 
are parsed (not executed) in this order.

## `duration`

After the set duration, all the tasks are killed and moirai exits.
