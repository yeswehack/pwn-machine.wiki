You can add you own function to the pm command line. pm is using [Click](https://click.palletsprojects.com/) to handle the parsing and auto-completion.

Let's make a new command group named `utils` with a command `hello` that print "Hello world !". 

To do so you need to create a python file with the name of your command inside $PM_PATH/cli/.

```python
#/$PM_PATH/cli/utils.py
import click

@click.group(name="utils")
def cli():
    """Usefull tools"""


@cli.command()
@click.argument("name", default=pm.machine_name)
def hello(name):
    """Say hello to the world"""
    click.echo(f"Hello {name} !")
```

pm is looking for a click object named cli, in the cli global scope you get access to pm, the Pwn-machine instance.
