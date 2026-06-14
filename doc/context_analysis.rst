.. Licensed under the Apache License: http://www.apache.org/licenses/LICENSE-2.0
.. For details: https://github.com/coveragepy/coveragepy/blob/main/NOTICE.txt


.. _context_analysis:

===========================================
Dynamic context coverage analysis guide
===========================================

.. versionadded:: 5.0

Coverage.py can record not only *whether* a line was executed, but also *in
which context* it was executed.  The most common use case is tracking which
test functions caused which lines of code to run.  This guide walks through
the full workflow: enabling dynamic contexts, collecting data, querying
results, generating context-aware reports, and integrating with pytest.

For a conceptual overview of static and dynamic contexts, see
:ref:`contexts`.


.. _context_tracking:

Tracking coverage by test function
----------------------------------

The built-in ``test_function`` strategy starts a new dynamic context every
time a function whose name begins with ``test`` (or is named exactly
``runTest``) is called.  Each test function becomes a separate context, and
coverage data is recorded independently for each one.


Configuration
.............

Enable dynamic contexts by setting ``dynamic_context`` in your configuration
file:

.. highlight:: ini

::

    # .coveragerc
    [run]
    dynamic_context = test_function

Or equivalently in ``pyproject.toml``:

.. highlight:: toml

::

    [tool.coverage.run]
    dynamic_context = "test_function"

You can also use ``setup.cfg`` or ``tox.ini`` with the ``coverage:`` prefix:

.. highlight:: ini

::

    [coverage:run]
    dynamic_context = test_function


Running tests with context tracking
...................................

Run your tests through coverage.py as usual::

    $ coverage run -m pytest tests/

Or with unittest::

    $ coverage run -m unittest discover

As each test function executes, coverage.py automatically records a separate
context using the fully qualified name of the test.  For example, a test
function ``test_login`` in the module ``tests.test_auth`` will produce a
context named ``tests.test_auth.TestAuth.test_login``.

After the run, the ``.coverage`` data file contains per-context coverage
data.  You can verify what was collected::

    $ coverage report --contexts=".*"
    Name                 Stmts   Miss  Cover
    ----------------------------------------
    myapp/auth.py           45      3    93%   tests.test_auth.TestAuth.test_login
    myapp/auth.py           45      8    82%   tests.test_auth.TestAuth.test_logout
    ...

.. tip::

    The initial context (before any test function runs) is an empty string.
    Code executed during module imports and test runner setup is recorded
    under this empty context.


How the test_function strategy works
....................................

The ``test_function`` strategy inspects the call stack each time a new frame
is entered.  If the function name starts with ``test`` or equals ``runTest``,
a new context is started using the fully qualified name (module path, optional
class name, and function name).

This means:

* ``test_something`` at module level produces the context
  ``module_name.test_something``.

* ``TestSuite.test_method`` inside a class produces
  ``module_name.TestSuite.test_method``.

* Nested helper functions called from within a test do **not** start a new
  context; they inherit the test function's context.

If both a static context (via ``--context`` or ``[run] context``) and a
dynamic context are active, they are joined with a pipe symbol (``|``), for
example ``python3|tests.test_auth.TestAuth.test_login``.


.. _context_querying:

Querying and analyzing context data
------------------------------------

Once you have collected data with dynamic contexts, there are several ways to
query and analyze it.


Command-line context filtering
..............................

The ``--contexts`` option filters any report to only include data from
matching contexts.  It accepts a comma-separated list of regular expressions
matched with :func:`re.search <python:re.search>`::

    # Show coverage only for a specific test
    $ coverage report --contexts="test_login"

    # Show coverage for all tests in a specific module
    $ coverage report --contexts="tests\.test_auth\..*"

    # Show coverage for multiple test patterns
    $ coverage report --contexts="test_login,test_signup"

This works with all reporting commands: :ref:`report <cmd_report>`,
:ref:`html <cmd_html>`, :ref:`json <cmd_json>`, :ref:`xml <cmd_xml>`, and
:ref:`lcov <cmd_lcov>`.


Using the CoverageData API
..........................

For programmatic analysis, use the :class:`.CoverageData` class.  It provides
methods to enumerate contexts, filter queries, and retrieve per-line context
information.

**Listing all measured contexts:**

.. code-block:: python

    import coverage

    cov = coverage.CoverageData(".coverage")
    cov.read()

    for ctx in sorted(cov.measured_contexts()):
        print(ctx)

Output example::

    (empty)
    tests.test_auth.TestAuth.test_login
    tests.test_auth.TestAuth.test_logout
    tests.test_views.TestDashboard.test_index

**Querying lines for a specific context:**

.. code-block:: python

    cov.set_query_context("tests.test_auth.TestAuth.test_login")
    lines = cov.lines("myapp/auth.py")
    print(f"Lines executed by test_login: {lines}")

**Querying with context regex patterns:**

.. code-block:: python

    cov.set_query_contexts([r"tests\.test_auth\..*"])
    lines = cov.lines("myapp/auth.py")
    print(f"Lines executed by test_auth tests: {lines}")

**Finding which tests ran each line:**

.. code-block:: python

    ctx_by_line = cov.contexts_by_lineno("myapp/auth.py")
    for lineno, contexts in sorted(ctx_by_line.items()):
        print(f"  Line {lineno}: {contexts}")

Output example::

    Line 12: ['tests.test_auth.TestAuth.test_login']
    Line 13: ['tests.test_auth.TestAuth.test_login']
    Line 25: ['tests.test_auth.TestAuth.test_login',
              'tests.test_auth.TestAuth.test_logout']
    Line 38: ['tests.test_auth.TestAuth.test_logout']

This makes it straightforward to identify which tests exercise specific code
paths, find untested lines, or detect tests that are duplicating coverage.


Direct SQLite queries
.....................

The ``.coverage`` file is a SQLite database (see :ref:`dbschema`).  For
advanced analysis, you can query it directly.  Use
:func:`.register_sqlite_functions` to enable numbits helper functions in your
SQLite connection:

.. code-block:: python

    import sqlite3
    from coverage.numbits import register_sqlite_functions

    conn = sqlite3.connect(".coverage")
    register_sqlite_functions(conn)
    cur = conn.cursor()

    # List all recorded contexts
    cur.execute("SELECT context FROM context ORDER BY context")
    for (ctx,) in cur.fetchall():
        print(repr(ctx))

    # Find which contexts executed a specific line (e.g., line 42)
    # in a specific file
    cur.execute("""
        SELECT c.context
        FROM line_bits lb
        JOIN file f ON f.id = lb.file_id
        JOIN context c ON c.id = lb.context_id
        WHERE f.path = ? AND num_in_numbits(?, lb.numbits)
    """, ("myapp/auth.py", 42))
    for (ctx,) in cur.fetchall():
        print(f"  Line 42 was run by: {ctx}")

    # Count how many lines each test function executed
    cur.execute("""
        SELECT c.context, COUNT(*)
        FROM line_bits lb
        JOIN context c ON c.id = lb.context_id
        GROUP BY c.context
        ORDER BY COUNT(*) DESC
    """)
    for ctx, count in cur.fetchall():
        print(f"  {ctx}: {count} lines")


.. _context_html_report:

Generating context-aware HTML reports
--------------------------------------

The HTML report can annotate each covered line with the contexts that
executed it.


Enabling context annotations
............................

Use the ``--show-contexts`` option when generating the HTML report::

    $ coverage html --show-contexts

Or configure it in your configuration file:

.. highlight:: ini

::

    # .coveragerc
    [html]
    show_contexts = True

Or in ``pyproject.toml``:

.. highlight:: toml

::

    [tool.coverage.html]
    show_contexts = true


Reading the HTML report
.......................

When ``show_contexts`` is enabled, each covered line in the HTML source
listing displays a context badge on the right margin showing the number of
contexts that executed that line (for example, "3 ctx").  Clicking the badge
expands it to show the full list of context names.

Lines with no dynamic context (for example, code executed during import) show
"(empty)".

Combining ``--show-contexts`` with ``--contexts`` lets you build focused
reports::

    # HTML report showing only test_auth contexts, with context labels
    $ coverage html --contexts="tests\.test_auth\..*" --show-contexts


Context annotations in JSON reports
...................................

The JSON report also supports context annotations.  Use ``--show-contexts``
with the json command::

    $ coverage json --show-contexts

When enabled, each line entry in the JSON output includes a ``contexts``
field listing the context names that executed it.  This is useful for
building custom analysis tools or dashboards on top of coverage data.

You can also configure it in the configuration file:

.. highlight:: ini

::

    # .coveragerc
    [json]
    show_contexts = True


.. _context_pytest:

Complete pytest integration
---------------------------

There are two ways to use dynamic contexts with pytest: running pytest under
``coverage run``, or using the `pytest-cov`_ plugin.

.. _pytest-cov: https://pypi.org/project/pytest-cov/


Method 1: coverage run with pytest (recommended)
................................................

This approach uses coverage.py directly with the built-in ``test_function``
strategy.  No additional plugins are required.

**Configuration file** (``.coveragerc``):

.. highlight:: ini

::

    [run]
    source = myapp
    dynamic_context = test_function

    [report]
    show_missing = True

    [html]
    show_contexts = True
    directory = htmlcov

**Run the tests**::

    $ coverage run -m pytest tests/

**Generate reports**::

    # Text report filtered to a specific test
    $ coverage report --contexts="test_login"

    # Full HTML report with context annotations
    $ coverage html

    # JSON report with context annotations
    $ coverage json --show-contexts


Method 2: pytest-cov with --cov-context
.......................................

If you prefer pytest-cov's integration, it provides the ``--cov-context``
option that calls :meth:`.Coverage.switch_context` for each test:

**Install pytest-cov**::

    $ pip install pytest-cov

**Run with context tracking**::

    $ pytest --cov=myapp --cov-context=test tests/

This produces the same per-test context data as ``dynamic_context =
test_function``, with context names derived from pytest's test IDs.

**Configuration file** (``pyproject.toml``):

.. highlight:: toml

::

    [tool.coverage.run]
    source = ["myapp"]

    [tool.coverage.report]
    show_missing = true

    [tool.coverage.html]
    show_contexts = true
    directory = "htmlcov"

    [tool.pytest.ini_options]
    addopts = "--cov=myapp --cov-context=test"


Programmatic context switching with conftest.py
...............................................

For fine-grained control, you can use a ``conftest.py`` fixture to call
:meth:`.Coverage.switch_context` directly.  This is useful when you want
custom context names (for example, including parameterized test values):

.. code-block:: python

    # tests/conftest.py
    import coverage
    import pytest


    @pytest.fixture(autouse=True)
    def coverage_context(request):
        """Set the coverage context to the current test's full name."""
        cov = coverage.Coverage.current()
        if cov is not None:
            # Use the full test node ID as the context name
            context_name = request.node.nodeid
            cov.switch_context(context_name)
        yield


This fixture automatically runs for every test, switching the dynamic context
to the test's `node ID`_ (for example,
``tests/test_auth.py::TestAuth::test_login[admin]``).

.. _node ID: https://docs.pytest.org/en/stable/explanation/fixtures.html

.. note::

    When using a ``conftest.py`` fixture to switch contexts, do **not** also
    set ``dynamic_context = test_function`` in your configuration.  Having
    two active dynamic context mechanisms will produce a
    "Conflicting dynamic contexts" warning.  The fixture replaces the
    built-in strategy entirely.


Workflow example: identifying untested code paths
.................................................

A practical workflow for finding code that is only exercised by certain tests:

#.  **Collect data with contexts**::

        $ coverage run -m pytest tests/

#.  **List all contexts** to see which tests were recorded::

        $ python -c "
        import coverage
        cov = coverage.CoverageData('.coverage')
        cov.read()
        for ctx in sorted(cov.measured_contexts()):
            print(ctx)"

#.  **Find lines covered by only one test** (potential fragility)::

        $ python -c "
        import coverage
        cov = coverage.CoverageData('.coverage')
        cov.read()
        for filename in cov.measured_files():
            ctx_map = cov.contexts_by_lineno(filename)
            for lineno, ctxs in sorted(ctx_map.items()):
                if len(ctxs) == 1 and ctxs[0] != '':
                    print(f'{filename}:{lineno}  only: {ctxs[0]}')"

#.  **Generate a context-aware HTML report** for visual inspection::

        $ coverage html --show-contexts


Performance considerations
--------------------------

Enabling dynamic contexts increases the amount of data collected, because
coverage data is stored separately for each context.  For large test suites
with thousands of tests, this can significantly increase the size of the
``.coverage`` data file and the time required to generate reports.

Tips for managing overhead:

* Use :ref:`source <source>` or :ref:`include/exclude <excluding>` to limit
  measurement to the code you care about.

* If you only need context data for specific test runs, enable it
  selectively rather than in your default configuration.

* Use ``--contexts`` to filter reports to the specific contexts you are
  interested in, rather than processing all context data.

* Dynamic contexts are not supported with the ``sys.monitoring`` core.  If
  you are using ``sys.monitoring`` (the default on Python 3.12+), coverage.py
  will automatically fall back to the ``sys.settrace`` core when dynamic
  contexts are enabled.  See :ref:`config_run_core` for details.


See also
--------

* :ref:`contexts` — conceptual overview of static and dynamic contexts
* :ref:`dbschema` — the SQLite database schema used to store context data
* :ref:`api_coveragedata` — the CoverageData API reference
* :ref:`config_run_dynamic_context` — configuration reference for ``dynamic_context``
