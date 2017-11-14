## Process

The process to execute the command looks something like this:

`Configure model` -> `Build model` -> `Parse command tree` -> `Binding` -> `Invocation`

#### Configure model

In the configuration step, we let the consumer of the API specify
the overall command structure.

#### Build model

We then build a model that represents the commands and their options,
argument and other settings such as description.

### Parse command tree

The next step is to parse the command tree. We do this by mapping our
model with the arguments provided by the consumer of the API.

Here we create mappings for options and arguments to the different commands
but we don't bind anything to the settings object (which do not exist yet).

### Binding

Now we can take the parsed command tree and it's assigned options and arguments
and bind the values to an instance of the leaf settings class.

### Invocation

Now we can instantiate the command itself and execute it by passing 
the bound settings to it.