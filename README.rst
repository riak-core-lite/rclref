rclref
===========

A reference implementation of a distributed key-value store using riak_core_lite.
More information on this project is provided `here <https://github.com/riak-core-lite/rclref/tree/master/docs>`_.

Requirements
------------

Erlang/OTP 27 or later. ``nix develop ./nix`` gives a shell with OTP 29 and rebar3.

Build
-----

::

    make release

Test
----

::

    make ct

Run
---

::

    make console

Try
---


Erlang interface (n_val = 3, r_val = 1, w_val = 1, see ``config/sys.config``)

::

    1> rclref_client:put(<<"dog">>, <<"cat">>).
    ok

    2> rclref_client:get(<<"dog">>).
    {ok,[<<"cat">>]}

    3> rclref_client:get(<<"dog">>, [{r_val, 3}]).
    {ok,[<<"cat">>,<<"cat">>,<<"cat">>]}

    4> rclref_client:list_keys().
    {ok,[<<"dog">>]}

    5> rclref_client:delete(<<"dog">>).
    ok

    6> rclref_client:get(<<"dog">>).
    {error,not_found}


More information:

* `rclref documentation <https://github.com/riak-core-lite/rclref/tree/master/docs>`_
* `Getting Started Guide <https://riak-core-lite.github.io/blog/pages/getting-started/>`_
* `Riak Core Lite Site <https://riak-core-lite.github.io/>`_

License
-------

Copyright 2020 Riki Otaki

Licensed under the Apache License, Version 2.0
