..
   SPDX-License-Identifier: AGPL-3.0-or-later

   ----------------------------------------------------------------------
   Copyright © 2024, 2025  Pellegrino Prevete

   All rights reserved
   ----------------------------------------------------------------------

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the License, or
   (at your option) any later version.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU Affero General Public License for more details.

   You should have received a copy of the GNU Affero General Public License
   along with this program.  If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)
.. role:: commandkey(strong)
.. role:: commandvalue(strong)

=====
gur
=====

---------------------------------------
Ur Github HTTP mirrors management tool
---------------------------------------
:Version: gur |version|
:Manual section: 1


Synopsis
========

:command:`gur` *[options]* *command* *key* *value*


Description
===========

Performs management operation on Ur mirrors.

For Github, it retrieves
information about public or private
repos and checks whether they
are conformant to the format.

For Gitlab, it retrieve artifacts
and reads project IDs.

Commands
=========

:command:`get` *key* (*package*)

  Reads the value for the selected key.  


:command:`check` *key* (*package*)

  Checks whether the selected key (or
  all if none) has been correctly set for
  the package mirror.


Keys
==========

:commandkey:`ci`

  Continuous Integration setup in mirror repository.


:commandkey:`env`

  Environment variables in a Gitlab mirror repository.


:commandkey:`secrets`

  Secret environment varibales in a Github mirror repository.


:commandkey:`log`

  Returns latest CI log for a mirror repository.


:commandkey:`repos`

  Returns all Ur repos in the target namespace.


:commandkey:`description`

  Description of mirror repository.


:commandkey:`homepage`

  Homepage of a mirror repository.


:commandkey:`topics`

  Topics of a mirror repository.


:commandkey:`project_id`

  Project ID for a gitlab.com repository.


:commandkey:`artifacts`

  Latest artifact for an Ur Gitlab mirror.


:commandkey:`releases`

  Get releases for an Ur Gitlab mirror.


:commandkey:`release`

  Downloads latest release assets for an Ur Gitlab mirror.


Values
========

:commandvalue:`package-name`

  An Ur package name (mirrors
  have same name with just the
  extra *-ur* suffix).


Credentials
============

*Gitlab.com* access tokens must be stored
in *$HOME/.config/gitlab.com/<namespace>.txt*.

If the namespace token is missing, the *default*
one will be selected instead.


Options
========

-N namespace

  Target namespace for the Ur
  repositories.


-W cache-dir

  Location where to temporary store
  resources.


-h

  Displays help.


-c

  Enable color output.


-v

  Enable verbose output.


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.


See also
========

:man:`ur`

  Reference utility to publish packages on the Ur,
  the decentralized, distributed, uncensorable, undeletable
  user repository and application store of Life and DogeOS.

:man:`gh`

  Github official client.

:man:`fur`

  Fallback Ur.

:man:`gl-dl`

  Program to download resources from Gitlab with or without
  an API key.

.. include:: variables.rst
