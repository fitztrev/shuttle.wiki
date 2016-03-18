There is also a terminal version available of the shuttle client. The terminal version uses the same `.shuttle.json` configuration file.

```
$ shuttle
+--------+---------------------------------------------------------------------+
| number | name                 | command                                       |
+--------+----------------------+-----------------------------------------------+
| 1      | Zeit.io              | ssh foo@zeit.io                               |
| 2      | Client X             | ssh bar@bar.com                               |
| 3      | Trapserver           | ssh trap@trap.com                             |
+--------+----------------------+-----------------------------------------------+

Enter a bookmark number to connect:
$ 3

connecting....
```


## Installation

You will need `Ruby 2` installed on your mac. If you don't have it, have a look at [rbenv](https://github.com/sstephenson/rbenv) and [ruby-build](https://github.com/sstephenson/ruby-build)

Install it yourself as:

    $ gem install shuttle_cli
    
Make sure to rehash your environment:

    $ rbenv rehash


The source of the gem can be found at: https://github.com/hendricius/shuttle-cli