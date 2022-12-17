Applications, even terminal ones benefit from interaction.  Typical terminal applications are can be 1) called with a set of options which specify mode of operation, 2) use STDIN for user data entry, 3) may optionally present a prompt or set of options.  Those that use Curses or Tickit have more powerful options.  Interaction in Term::Graille applications use Term::ReadKey for the interactions.  This way keyp[resses directly affect the the operation while the program is running.  The Keyboard is queried several times a second and the running programme reacts to the key presses.  Unlike Event driven applications (like those using Curses and Tickit), this is a simpler method, not reliant on threads and has minimal external dependencies.

Several components are required to achieve this.

### Internal operation

1) `Term::ReadKey` is dependency, and is used to query the Keyboard
2) `Time::HiRes` is another dependency and is used to allow fractional second querying
3) `Term::Graille::Interact` creates an object that uses the above two.
> * It captures the Key presses
> * Using the key pressed it has an internal dispatcher that calls a function based on the Key pressed.
> * It has an internal variable store that can be used to set parameters to pass to these functions
> * The dispatch table can be over-ridden by Objects (like widgets) which if activated may trap some of the keys
> * The Interact object can load, activate, deactivate these external widgets (like menus, and file selectors)
> * If Debug mode is set, it emits the Keys pressed and the current active object on the screen at a posi
> * sometimes actions happen regardless, even when no key has been pressed (e.g. animations.  An updateAction is executed if it has been defined at the end of every key check cycle.


### How to use `Term::Graille::Interact`

At its simplest Terrm::Graille Interact is used like any other Perl Module: the module is `use`d, then a `new` instance created, then key actions defined, then the module is activated.

```
use Term::Graille;
use Term::Graille::Interact;

my $io=Term::Graille::Interact->new();

$io->addAction(                             # add action for key press
                    "Am",                   # Am is returned for up arrow
                   {note=>"up arrow:cursor up ",       # a note for help subsystem
                    proc=>sub{my $self,@args)=@_ ...}  # the action
                    } ); 	

$io->run();         # start trapping keypresses

```


#### Adding widgets

 `io->addObject({objectId=>$objectId, object=>$object,actions=>$actions, trigger=>$trigger});`

Adds an object that consumes Key presses.  Without this only the main program ("MAIN" traps and acts on Key presses.  These are typically widgets. if nn objectId is defined it makes one up (usually ~/o\d+/), actions are not generally required as they are defined in the widget object, and trigger is a key press that if pressed on the MAIN widget will activate the object.

To add a [menu object]() for example one may use: -

```
$io->addObject(object => $menu,trigger=>"m");
```



