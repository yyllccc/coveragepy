.. Licensed under the Apache License: http://www.apache.org/licenses/LICENSE-2.0
.. For details: https://github.com/coveragepy/coveragepy/blob/main/NOTICE.txt

.. This file is processed with cog to create the tabbed multi-syntax
   configuration examples.  If those are wrong, the quality checks will fail.
   Running "make prebuild" checks them and produces the output.

.. [[[cog
    from cog_helpers import show_configs
.. ]]]
.. [[[end]]] (sum: 1B2M2Y8Asg)


.. _contexts:

====================
Measurement contexts
====================

.. versionadded:: 5.0

Coverage.py measures whether code was run, but it can also record the context
in which it was run.  This can provide more information to help you understand
the behavior of your tests.

There are two kinds of context: static and dynamic.  Static contexts are fixed
for an entire run, and are set explicitly with an option.  Dynamic contexts
change over the course of a single run.

.. _static_contexts:

Static contexts
---------------

A static context is set by an option when you run coverage.py.  The value is
fixed for the duration of a run.  They can be any text you like, for example,
"python3" or "with_numpy".  The context is recorded with the data.

When you :ref:`combine multiple data files <cmd_combine>` together, they can
have differing contexts.  All of the information is retained, so that the
different contexts are correctly recorded in the combined file.

A static context is specified with the ``--context=CONTEXT`` option to
:ref:`the coverage run command <cmd_run>`, or the ``[run] context`` setting in
the configuration file.


.. _dynamic_contexts:

Dynamic contexts
----------------

Dynamic contexts are found during execution.  They are most commonly used to
answer the question "what test ran this line?," but have been generalized to
allow any kind of context tracking.  As execution proceeds, the dynamic context
changes to record the context of execution.  Separate data is recorded for each
context, so that it can be analyzed later.

There are three ways to enable dynamic contexts:

* you can set the ``[run] dynamic_context`` option in your .coveragerc file, or

* you can enable a :ref:`dynamic context switcher <dynamic_context_plugins>`
  plugin, or

* another tool (such as a test runner) can call the
  :meth:`.Coverage.switch_context` method to set the context explicitly.
  The pytest plugin `pytest-cov`_ has a ``--cov-context`` option that uses this
  to set the dynamic context for each test.

.. _pytest-cov: https://pypi.org/project/pytest-cov/

.. highlight:: ini

The ``[run] dynamic_context`` setting has only one option now.  Set it to
``test_function`` to start a new dynamic context for every test function:

.. [[[cog
    show_configs(
        ini=r"""
            [run]
            dynamic_context = test_function
            """,
        toml=r"""
            [tool.coverage.run]
            dynamic_context = "test_function"
            """,
        )
.. ]]]

.. tabs::

    .. code-tab:: toml
        :caption: pyproject.toml

        [tool.coverage.run]
        dynamic_context = "test_function"

    .. code-tab:: ini
        :caption: .coveragerc

        [run]
        dynamic_context = test_function

    .. code-tab:: toml
        :caption: .coveragerc.toml

        # You can also use sections like [tool.coverage.run]
        [run]
        dynamic_context = "test_function"

    .. code-tab:: ini
        :caption: setup.cfg or tox.ini

        [coverage:run]
        dynamic_context = test_function

.. [[[end]]] (sum: G1Fc1tVhgd)

Each test function you run will be considered a separate dynamic context, and
coverage data will be segregated for each.  A test function is any function
whose name starts with "test", or the ``runTest`` method used by
:mod:`unittest`.  The context is recorded as the test's fully-qualified name,
joining the module, any class, and the function with dots, for example
``tests.test_math.test_addition`` or ``tests.test_math.TestMath.test_addition``.

If you have both a static context and a dynamic context, they are joined with a
pipe symbol to be recorded as a single string.

Initially, when your program starts running, the dynamic context is an empty
string.  Any code measured before a dynamic context is set will be recorded in
this empty context.  For example, if you are recording test names as contexts,
then the code run by the test runner before (and between) tests will be in the
empty context.

Dynamic contexts can be explicitly disabled by setting ``dynamic_context`` to
``none``.

.. _context_pytest:

Tracking tests with pytest
--------------------------

To record which test ran each line, enable the ``test_function`` dynamic
context and run your test suite under coverage.py the way you normally would:

.. code::

    $ coverage run -m pytest
    $ coverage html --show-contexts

Each test is recorded as a separate context, so the HTML report can then show
you which tests executed each line.  A complete configuration looks like this:

.. tabs::

    .. code-tab:: toml
        :caption: pyproject.toml

        [tool.coverage.run]
        source = ["mypackage"]
        dynamic_context = "test_function"

        [tool.coverage.html]
        show_contexts = true

    .. code-tab:: ini
        :caption: .coveragerc

        [run]
        source = mypackage
        dynamic_context = test_function

        [html]
        show_contexts = true

If you use the `pytest-cov`_ plugin, you can set the dynamic context with its
``--cov-context`` option instead of the ``dynamic_context`` setting:

.. code::

    $ pytest --cov=mypackage --cov-context=test

Note that pytest-cov names each context with pytest's node id, such as
``tests/test_math.py::test_addition``, while ``dynamic_context = test_function``
records the dotted qualified name, ``tests.test_math.test_addition``.  Keep this
difference in mind when writing the context patterns described in
:ref:`context_reporting`.


.. _context_reporting:

Context reporting
-----------------

The ``coverage report`` and ``coverage html`` commands both accept
``--contexts`` option, a comma-separated list of regular expressions.  The
report will be limited to the contexts that match one of those patterns.

The ``coverage html`` command also has ``--show-contexts``.  If set, the HTML
report will include an annotation on each covered line indicating the number of
contexts that executed the line.  Clicking the annotation displays a list of
the contexts.

These options have configuration-file equivalents.  Set ``show_contexts`` in the
``[html]`` section to ``true`` to always include the per-line context
annotations in HTML reports; ``show_contexts`` in the ``[json]`` section does the
same for JSON reports.  Set ``contexts`` in the ``[report]`` section to a list of
regular expressions to limit any report to the matching contexts.

Context patterns are matched with :func:`re.search <python:re.search>`, so they
match anywhere in the context name unless you anchor them.  For example, to
build an HTML report showing only the lines covered by one test:

.. code::

    $ coverage html --show-contexts --contexts=test_addition


.. _context_analysis:

Analyzing context data
----------------------

.. highlight:: python

For custom analysis, read the data file with the :class:`.CoverageData` API.
:meth:`.CoverageData.measured_contexts` returns the set of every context that
was recorded::

    import coverage

    data = coverage.CoverageData()
    data.read()

    for context in sorted(data.measured_contexts()):
        print(context)

To see what one test covered, narrow queries to one or more contexts.  Use
:meth:`.CoverageData.set_query_contexts` to match context names with regular
expressions (using :func:`re.search <python:re.search>`), or
:meth:`.CoverageData.set_query_context` for a single exact match.  The next
:meth:`.CoverageData.lines` (or :meth:`.CoverageData.arcs`) call then returns
only the data for those contexts::

    data.set_query_contexts([r"test_addition$"])
    for filename in data.measured_files():
        print(filename, data.lines(filename))

    data.set_query_contexts(None)   # remove the filter

To go the other way and find which tests ran each line, clear the filter and
use :meth:`.CoverageData.contexts_by_lineno`, which maps each line number to the
list of contexts that executed it::

    data.set_query_contexts(None)
    line_contexts = data.contexts_by_lineno("mypackage/math.py")
    for lineno, contexts in sorted(line_contexts.items()):
        print(lineno, contexts)


Raw data
--------

For more advanced reporting or analysis, the .coverage data file is a SQLite
database. See :ref:`dbschema` for details.
