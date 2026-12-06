.. SPDX-FileCopyrightText: 2026 Anna <cyber@sysrq.in>
.. SPDX-License-Identifier: WTFPL
.. No warranty.

Plugin How-To
=============

Let's say, hypothetically,
there is a valuable source of data
that's not yet supported by any of official™ find-work plugins.
You also would like to mog find-work maintainers by writing such plugin first.
No problem,
let's start with the boilerplate:

.. prompt:: bash

   git clone https://git.sysrq.in/find-work-plugins
   cp -r find-work-plugins/find-work-example find-work-skibidi

When you are done with :manpage:`mv(1) <mv.1>` and :manpage:`sed(1) <sed.1>`,
take a look at :file:`pyproject.toml`:

.. code-block:: toml

   [project.entry-points."find_work.plugins.v1"]
   skibidi = "find_work.plugins.skibidi"

This is how find-work discovers your *skibidi* plugin.

.. note::

   Entry points are versioned for forward compatibility with new major releases
   that can potentially introduce breaking changes to the plugin API.
   Any incompatible plugins will be silently ignored by find-work.

Open :file:`find_work/plugins/skibidi/__init__.py` in your ``$EDITOR`` and look at the hooks.
If you don't understand what's going on there,
start a pet project that uses :pypi:`click` and :pypi:`pluggy`
as it's out of scope of this guide.

:py:meth:`~.attach_base_command` and :py:meth:`~.setup_base_command` are self-descriptory.
It's a little bit harder to understand why we need :py:meth:`~.get_command_by_name`.
The point is, this sigma hook allows users to define aliases (custom commands) and execute them with ``find-work exec``.

How to use options
------------------

.. seealso:: API reference:

   - :py:mod:`find_work.core.cli.options`

Now open :file:`find_work/plugins/skibidi/options.py` in your ``$EDITOR``.
Your options are :pypi:`pydantic` models for a reason —
Pydantic provides so much needed validation for config files
where users define their aliases (custom commands).

Options in find-work are hierarchical:
the root node is :py:class:`~.MainOptions`.
An instance of this class is initialized with the global command-line flags
right after you call find-work.
Then plugins attach their options to this object in their :py:func:`~.setup_base_command` hooks.
Again, this is a requirement to be able to call commands both directly via ``find-work skibidi`` and indirectly via ``find-work exec``.
Plugins themselves can have nested options for commands and so on and so on.

So, everything is clear now except the :py:attr:`~.OptionsBase.attr_order` property.
It is required for caching,
so you kinda have to understand how it works.

How caching works
-----------------

.. seealso:: API reference:

   - :py:mod:`find_work.core.types.breadcrumbs`
   - :py:mod:`find_work.core.cache`

find-work strives to be a responsible command-line utility with a good reputation,
that's why it always advertises itself in the User-agent string
(your plugin needs to do the same,
so please use :pypi:`aiohttp` and :pypi:`requests` session constructors from :py:mod:`find_work.core.utils`!)
and does not refetch data when it's not too old yet.
As a bonus, users never have to wait
if they accidentally close their terminal tab —
the data will be loaded from the cache instantly.

Every cache item needs a key.
Here it's the "breadcrumbs" object that gets converted into a byte string.
You can :py:meth:`~.Breadcrumbs.feed` it values and :py:meth:`~.Breadcrumbs.feed_option` key-value data of supported types.
Before your plugin gets to it, it's already been fed:

1. The current :py:meth:`~datetime.date.toordinal` day number
2. ``--category=…`` *(if present)*
3. ``--maintainer=…`` *(if present)*

They you most likely want to feed it:

1. The name of your plugin:

   .. code-block:: python

      options.breadcrumbs.feed("skibidi")

2. The minimal set of :py:class:`SkibidiOptions` attributes
   that make it fetch the same data:

   .. code-block:: python

      for key in plugin_options.attr_order:
         options.breadcrumbs.feed_option(key, plugin_options[key])

3. The name of your command:

   .. code-block:: python

      options.breadcrumbs.feed("gyatt")

4. The minimal set of :py:class:`GyattCmdOptions` attributes (if any)
   that make it fetch the same data.

How to implement commands
-------------------------

Now open :file:`find_work/plugins/skibidi/cli.py` in your ``$EDITOR``.
This is where the step-by-step guide begins.
Let's write some code!

Step 1. Define a Click group
````````````````````````````

.. code-block:: python

   @click.group(cls=ClickAliasedGroup)
   def skibidi() -> None:
       ...

A Click group is the entry point for your plugin.
Using :py:class:`ClickAliasedGroup` allows defining aliases for your subcommands.
To define aliases for the group itself,
list them in your :py:meth:`~.attach_base_command` hook implementation.

Now let's tell Click to pass us the options object:

.. code-block:: python
   :emphasize-lines: 2,4

   @click.group(cls=ClickAliasedGroup)
   @click.pass_obj
   def skibidi(options: MainOptions) -> None:
      plugin_options = SkibidiOptions.model_validate(options.children["skibidi"])

:py:class:`SkibidiOptions` have already been initialized in your :py:meth:`~.setup_base_command` hook implementation,
model validation is here only to please static type checkers.
Next let's add a command-line flag to enable rizzing:

.. code-block:: python
   :emphasize-lines: 2,6

   @click.group(cls=ClickAliasedGroup)
   @click.option("-r", "--rizz", is_flag=True)
   @click.pass_obj
   def skibidi(options: MainOptions, rizz: bool = False) -> None:
      plugin_options = SkibidiOptions.model_validate(options.children["skibidi"])
      plugin_options.repo = repo

As you might've noticed,
there are no help strings.
This is intentional to reduce distraction and focus on code.

Step 2. Define a Click command
``````````````````````````````

You could write something like this:

.. code-block:: python

   @skibidi.command(aliases=["gtt"])
   @click.pass_obj
   def gyatt(options: MainOptions) -> None:
       _gyatt(options)

It kinda works.
Your users will be able to call ``find-work skibidi gyatt`` directly
but they won't be able to define aliases (custom commands).

When commands are executed with ``find-work exec``
the usual top-down order is completely screwed up.
To deal with this mess your :py:func:`gyatt` command function should be able to process a special case
when it is called via :py:meth:`Context.invoke() <click.Context.invoke>` and receives ``init_parent=True``.

Your :py:func:`skibidi` group function would also need to support being called indirectly via :py:meth:`Context.invoke() <click.Context.invoke>`.
In this case no changes should be made to :py:class:`SkibidiOptions`
as they will be handled by ``find-work exec``.

.. code-block:: python
   :emphasize-lines: 7-8,12,14-16

   @click.group(cls=ClickAliasedGroup)
   @click.option("-r", "--rizz", is_flag=True)
   @click.pass_obj
   def skibidi(options: MainOptions, rizz: bool = False, *,
               indirect_call: bool = False) -> None:
      plugin_options = SkibidiOptions.model_validate(options.children["skibidi"])
      if not indirect_call:
         plugin_options.repo = repo


   @skibidi.command(aliases=["gtt"])
   @click.pass_context
   def gyatt(options: MainOptions, *, init_parent: bool = False) -> None:
       options: MainOptions = ctx.obj
       if init_parent:
           ctx.invoke(skibidi, indirect_call=True)
       _gyatt(options)

While at it, let's also add basic support for caching:

.. code-block:: python
   :emphasize-lines: 6,10-11,20

   @click.group(cls=ClickAliasedGroup)
   @click.option("-r", "--rizz", is_flag=True)
   @click.pass_obj
   def skibidi(options: MainOptions, rizz: bool = False, *,
               indirect_call: bool = False) -> None:
      options.breadcrumbs.feed("skibidi")
      plugin_options = SkibidiOptions.model_validate(options.children["skibidi"])
      if not indirect_call:
         plugin_options.repo = repo
      for key in plugin_options.attr_order:
         options.breadcrumbs.feed_option(key, plugin_options[key])


   @skibidi.command(aliases=["gtt"])
   @click.pass_context
   def gyatt(options: MainOptions, *, init_parent: bool = False) -> None:
       options: MainOptions = ctx.obj
       if init_parent:
           ctx.invoke(skibidi, indirect_call=True)
      options.breadcrumbs.feed("gyatt")
       _gyatt(options)

And don't forget to register your new command in your :py:meth:`~.get_command_by_name` hook implementation!

Step 3. Implement your command
``````````````````````````````

Implementing :py:func:`_gyatt` is entirely up to you!
Let's, however, review common patterns.

1. Use lazy imports,
   as importing third-party modules in the top scope can significantly slow down find-work.

2. Use methods of :py:class:`~.MainOptions` with :py:class:`~.Status` and :py:class:`~.Result` messages instead of :py:func:`click.echo`.

3. Use :py:class:`~.ProgressDots` to display progress.

4. Use abstract reporters. Example:

   .. code-block:: python

      with options.get_reporter_for(int) as reporter:
          for result in range(10):
              reporter.add_result(result)

   There are built-in reporters available for the following types:

   - :py:class:`~.BugView`
   - :py:class:`~.PkgcheckResultsGroup`
   - :py:class:`~.VersionBump`

   For custom result types you'll have to write your own reporters.

How to deal with custom result types
------------------------------------

.. seealso:: API documentation:

   - :py:mod:`find_work.core.reporters`

Let's write a boring result reporter that prints integers to the console.
All reporters need to be registered in :file:`pyproject.toml`:

.. code:: toml

   [project.entry-points."find_work.reporters.v1"]
   ConsoleIntReporter = "find_work.plugins.integer.reporters:ConsoleIntReporter"

Then write something like this:

.. code:: python

   class ConsoleIntReporter(AbstractReporter[int]):
       reporter_name = "console"
       result_type = int

       def add_result(self, item: int) -> None:
           self.options.echo(item)

Out-of-the-box find-work supports "console", "html", "json" and "xml" reporters.
Need something else, e.g. "csv"?
Well…

.. code:: python

   class CsvIntReporter(AbstractReporter[int]):
       reporter_name = "csv"
       result_type = int

       def add_result(self, item: int) -> None:
           self.options.echo(item)
