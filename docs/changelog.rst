:tocdepth: 2

Changelog
=========

See the `Releases page`_ on GitHub for a complete list of commits that are
included in each version.

.. _release-3.6.0:

3.6.0 (unreleased)
------------------

New features:

- Add a ``stderr`` parameter to
  :py:func:`~craft_cli.pytest_plugin.raises_craft_error` to match on the
  ``stderr`` of a :py:class:`~craft_cli.errors.CraftCommandError`, which the
  emitter shows to the user when reporting the error.
- If a command doesn't define the ``overview`` attribute, its class docstring
  is now used as the overview.
- If a command doesn't define the ``help_msg`` attribute, the first paragraph
  of its class docstring is now used as the help message.

Bug fixes:

- Strip terminal escape sequences, such as colours from a subprocess's output,
  from the log file. Output shown in the terminal keeps its formatting.

.. _release-3.5.0:

3.5.0 (2026-11-18)
------------------

New features:

- Add negative assertion methods to the ``emitter`` test fixture, such as
  :py:meth:`.RecordingEmitter.assert_no_message`, to verify that a message was
  never emitted.
- Add an optional ``pytest`` dependency group (``craft-cli[pytest]``) to track
  the minimum pytest version required by the ``emitter`` test plugin.
- Add a :py:func:`~craft_cli.pytest_plugin.raises_craft_error` helper to assert
  that a :py:class:`~craft_cli.errors.CraftError` is raised while matching on
  its ``details``, ``resolution``, ``docs_url`` and ``retcode`` fields, which
  ``pytest.raises``' ``match`` parameter cannot reach.
- Add an ``allow_abbrev`` parameter to :py:class:`~craft_cli.dispatcher.Dispatcher`.
  Set it to ``False`` to require command options to be written in full instead
  of accepting abbreviations, such as ``--dest`` for ``--destination``.

Bug fixes:

- The ``emitter`` test fixture now rejects a negative ``advance`` amount,
  matching the behavior of the real progress bar.
- The ``emitter`` test plugin now reports a clear, actionable error message
  when pytest is not installed, instead of a bare ``ModuleNotFoundError``.
- Strip stray carriage returns when outputting to a file rather than a TTY.
- Handle permanent progress messages with multi-line content.
- Ignore broken pipes on output streams.
- Reset terminal styling after ``Emitter.open_stream``.

.. _release-3.4.1:

3.4.1 (2026-06-17)
------------------

Bug fixes:

- Command help no longer shows hidden commands in the "See also" section.

.. _release-3.4.0:

3.4.0 (2026-04-08)
------------------

New features:

- Add a ``units`` parameter :py:meth:`.Emitter.progress_bar` to label the units of
  the displayed progress.

.. _release-3.3.0:

3.3.0 (2026-03-05)
------------------

New features:

- Add an ``allow_default_command`` parameter to :py:class:`craft_cli.Dispatcher` to
  allow using a default command.

.. _release-3.2.0:

3.2.0 (2025-09-09)
-------------------

New features:

- Make :py:meth:`.Emitter.report_error()` public.
- Add a :py:meth:`.Emitter.warning()` method for indicating recoverable errors or
  potentially undesired behavior to the user.

.. _release-3.1.2:

3.1.2 (2025-07-22)
-------------------

Bug fixes:

- Fixed the many spurious errors when stopping the printer during tests.

.. _release-3.1.1:

3.1.1 (2025-07-18)
-------------------

Bug fixes:

- Correct a typo in the deprecation notice for using the default command.

.. _release-3.1.0:

3.1.0 (2025-07-17)
-------------------

New features:

- To improve readability, multi-line details in error messages now start on a new line.

Bug fixes:

- `#334`_ The cursor is now always displayed after Craft CLI exits.

Deprecations:

- Add a deprecation notice when the dispatcher's default command is used.
  Support for default commands will be removed in a future release.

3.0.0 (2025-03-27)
-------------------

Breaking changes

    - Deprecates support for Python 3.8 and adds support for Python 3.11
      and 3.12.

New features

    - Add an ``append_to_log`` method to the emitter, which reads from a file
      and dumps it directly into the log.
    - Add a ``log_filepath`` read-only property to the emitter.

2.15.0 (2025-01-23)
--------------------

This release deprecates craft-cli 2.14.0, which is considered broken and
should not be used.

- Fixes an error with the ``completion`` module's interaction with newer
  projects based on craft-application.

2.14.0 (2025-01-21)
--------------------

- Add a ``prompt`` method to the emitter for asking user for an input.
- Add a ``completion`` module for generating bash auto-completion scripts.

2.13.0 (2024-12-16)
--------------------

- Show error details in every mode except quiet.

2.12.0 (2024-12-13)
--------------------

- Remove the ``assert_error`` pytest plugin method. For checking errors, we
  recommend using ``capsys`` instead.
- Add a ``confirm`` method to the emitter for asking a yes-no question.

2.11.0 (2024-12-12)
--------------------

- Hide positional arguments from extended help if the argument does not
  provide any help text.
- Remove markdown code block back ticks from plain text help output.
- Add a new ``assert_error`` to the pytest plugin for testing.

2.10.1 (2024-11-11)
--------------------

- Fix an issue where setting an ``Emitter`` to the same mode multiple times
  resulted in multiple greetings.
- Hidden commands can no longer show up as suggested alternatives when an
  invalid command is entered by the user.

2.10.0 (2024-10-31)
--------------------
- Support adding a link to documentation in help messages.

2.9.0 (2024-10-22)
-------------------

- The ``Dispatcher.pre_parse_args()`` method now accepts an ``app_config``
  parameter, which is used to instantiate the command that will be validated.

2.8.0 (2024-10-10)
-------------------
- Positional arguments are now displayed in 'help' outputs.
- The terminal cursor is now hidden during execution.

2.7.0 (2024-09-05)
-------------------
- Add a new ``CraftCommandError`` class for errors that wrap command output
- Fix the reporting of error messages containing multiple lines

2.6.0 (2024-07-02)
-------------------
- Disable exception chaining for help/usage exceptions
- Support a doc slug in CraftError in addition to full urls

.. _Releases page: https://github.com/canonical/craft-cli/releases

.. _#334: https://github.com/canonical/craft-cli/issues/334
