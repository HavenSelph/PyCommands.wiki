
# PyCommandsTool
## Command
Command is used to internally generate command objects. It is also useful to know its inner workings if you intend to work more closely with the tool itself.
### Variables
| Name | Description | Extra Info
|-|-|-|
|`funct`|The function the command points to
|`names`|All names pointing to this command
|`name`|The default name of this function|value of `names[0]`
|`args`|All argument values, existing and not|value of `inspect.getfullargspec(funct)`
|`params`|Only arguments that exist|value of `inspect.signature(funct).parameters`
|`does`|A short description about the command
|`help_msg`|A long description about the command, recommended that you use `set_help_msg()` to retain default formatting. | value of `usage`

### Functions
#### `run`
Takes any arguments and keyword arguments and passes them to this command's `funct`
Instead of allowing exceptions to pass, this function catches them and returns them. Not used internally but could be useful for custom code.
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
| `args` | `tuple/list` | No | Positional arguments for function.
| `kwargs` | `dict` | No | Keyword arguments for function.
```python
def run(self, *args, **kwargs):  
    try:  
        return [0, self.funct(args, kwargs)]  
    except Exception as e:  
        return [1, e]
```
#### set_help_msg
Sets the help message of the command and retains default formatting style. 
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
| `msg` | `string` | Yes | String that will be set as help message.  |
| `show_aliases` | `boolean` | No | Whether or not to show ALL names pointing to this command in this help message.
| `show_usage` | `boolean` | No | Whether or not to show default generated usage string.
```python
def set_help_msg(self, msg, show_aliases=False, show_usage=False):  
    if show_aliases:  
        self.help_msg = self.usage if show_usage else "" + "\nNames: " + " | ".join(self.names) + msg  
    else:  
        self.help_msg = self.usage if show_usage else "" + msg
```
### usage (property)
Returns a commands name, its short description, then all arguments that can be passed.
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
| `name` | `string` | No | Will replace the commands default name in the returned value
```python
@property  
def usage(self, name: str = None):  
    if not name:  
        name = self.name  
    params = "|"  
  if not self.params:  
        params = "| this command does not take any parameters"  
  for param in self.params:  
        params += f" <{param}>  "  
  
  return f"| {name}: {self.does}" + "\n" + params
```

## Commands
### Errors
| Error | Inherits | Thrown
|--|--|--|
|`CommandExists`|`TypeError`|`add_command` passed a name that already exists
|`NoSuchCommand`|`KeyError`|`execute` or `execute_no_parse` passed a name that does not exist
|`ParseError`|`SyntaxError`|Inherited by parse errors so you can catch this instead of each individual one.
|`NoValidInput`|`ParseError`|`parse` passed an empty value: `""` or `None`
|`OperatorError`|`ParseError`|`parse` passed an invalid format with `=` or `#`
|`ListError`|`ParseError`|`parse` passed an invalid list format
|`PositionalPlacementError`|`ParseError`|`parse` passed a positional argument after a keyword one.

### Arugments
| Name | Expected Value | Required | Description
|-|-|-|-|
|`no_such_command_flag`|`string`|No|`{}` replaced with command
|`no_valid_input_flag`|`string`|No|
|`operator_error_flag`|`string`|No|
|`list_error_flag`|`string`|No|
|`positional_placement_flag`|`string`|No|
|`register_help_command`|`boolean`|No|
|`register_exit_command`|`boolean`|No|Uses python's `exit()`
|`register_aliases_command`|`boolean`|No|

### Variables
| Name | Description | Extra Info
|--|--|--|
|`CommandsNoAliases`| All command names without the aliases.|Use `keys()` for all command names. 
|`NoSuchCommandFlag`| Flag for `NoSuchCommand`
|`NoValidInputFlag`| Flag for `NoValidInput`
|`OperatorErrorFlag`| Flag for `OperatorErrorFlag`
|`ListErrorFlag`| Flag for `ListError`
|`PositionalPlacementErrorFlag`| Flag for `PositionalPlacementError`

### Private Functions
#### __add_command
Adds the command passed by `add_command` to the dictionary.
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`command`|`Command` *(the above Command class)*|Yes|
```python
def __add_command(self, command):  
    for name in command.names:  
        if name in self:  
            raise self.CommandExists(  
                f"Name or alias assigned to function {command.funct.__name__} is duplicate: {name}"  
  )  
        else:  
            self[name] = command  
    self.commands_no_aliases.append(command.names[0])
```
#### __help_command
Included help command. Lists all commands, or a specific commands info. 
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`command`|`string`|No|If passed, will show that commands help message.
```python
def __help_command(self, command=None):  
    if command:  
        print(self[command].help_msg)  
    else:  
        print("List of available commands: ")  
        for command in self.commands_no_aliases:  
            print(self[command].usage, end="\n" * 2)
```

#### __aliases
Included aliases command. Lists all aliases of a specific command,
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`command`|`string`|Yes|Command to list aliases for.
```python
def __aliases(self, command):  
    try:  
        if self[command]:  
            pass  
 except self.NoSuchCommand:  
        return 1  
  print(f"Registered aliases for {command}")  
    print(", ".join(self[command].names))
```
### Functions
#### add_command
Used to add a command.
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`names`|`list/tuple`|No|If left blank, will use functions name. Can pass as many as you want.
|`does`|`string`|No|Short description of the command and what it does.
```python
def add_command(self, *names, does=None):  
    def inner_fn(funct):  
        self.__add_command(Command(funct, names, does or "No information provided for this command"))  
        return funct  
  
    return inner_fn
```

Example code:
```python
# You can add commands this way:
@Commands.add_command(does="Adds a and b")
def add(a, b):
	print(a+b)

def subtract(a, b):
	print(a-b)

# Or this way:
subtract = Commands.add_command(does="Adds a and b")(subtract)
```
#### excute
Parses and executes  user_input.
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`user_input`|`string`|Yes|

```python
def execute(self, user_input):  
    command, kwargs = self.parse(user_input)  
    if command[0] in self.keys():  
        return 0, self[command[0]].funct(*command[1:], **kwargs), command[0], command[1:], kwargs  
    else:  
        raise self.NoSuchCommand(self.NoSuchCommandFlag.format(command[0]))
```

#### execute_no_parse
Executes input passed to it. Doesn't parse.
| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`cmd`|`string`|Yes
|`args`|`list/tuple`|No
|`kwargs`|`dictionary`|No

```python
def execute_no_parse(self, cmd: str, *args, **kwargs):  
    if cmd == "":  
        raise self.NoValidInput(self.NoValidInputFlag)  
    if cmd in self.keys():  
        return 0, self[cmd](args, kwargs), cmd, args, kwargs  
    else:  
        raise self.NoSuchCommand(self.NoSuchCommandFlag.format(cmd[0]))
```

#### parse
Parses user input. Uses operators to distinguish certain values:
- List: [value1,value2,value3] or (value1,value2,#integervalue) CANNOT USE SPACES
- Integer:  #23
- Keyword: argument=value or argument=[value1, #integer1]

| Argument | Expected Value | Required |Description |
|--|--| --| -- |
|`value`|`string`|Yes| 
```python
def parse(self, value=None):  
    if not value:  
        raise self.NoValidInput(  
            "No valid input was received"  
  )  
    args = []  
    kwargs = {}  
    for argument in split(value):  
        if "=" in argument:  
            if argument == "=" and args:  
                raise self.OperatorError(  
                    self.OperatorErrorFlag  
                )  
            a, b = argument.split("=")  
            if b[0] == "#" and b[1:].isnumeric() and args:  
                kwargs[a] = int(b[1:])  
            elif [b for check in ["[", "(", ")", "]"] if (check in b)] and args:  
                if (b[0] == "[" and b[-1] == "]") or (b[0] == "(" and b[-1] == ")"):  
                    kwargs[a] = b.replace("[", "").replace("(", "").replace("]", "").replace(")", "").split(",")  
            else:  
                kwargs[a] = b  
        elif [argument for check in ["[", "(", ")", "]"] if (check in argument)] and args:  
            if (argument[0] == "[" and argument[-1] == "]") or (argument[0] == "(" and argument[-1] == ")"):  
                args.append(argument.replace("[", "").replace("(", "").replace("]", "").replace(")", "").split(","))  
            else:  
                raise self.ListError(  
                    self.ListErrorFlag  
                )  
  
        elif argument[0] == "#" and argument[1:].isnumeric() and kwargs == {} and args:  
            args.append(int(argument[1:]))  
        else:  
            if kwargs == {}:  
                args.append(argument)  
            else:  
                raise self.PositionalPlacementError(  
                    self.PositionalPlacementErrorFlag  
                )  
    if not args:  
        raise self.NoValidInput(  
            self.NoValidInputFlag  
        )  
    return [args, kwargs]
```