# NAME

OpenQA::Client - special version of Mojo::UserAgent that handles authentication

# SYNOPSIS

```perl
use OpenQA::Client;

# create new UserAgent that is meant to talk to localhost. Reads key
# and secret from config section [localhost]
my $ua = OpenQA::Client->new(api => 'localhost');

# specify key and secret manually
my $ua = OpenQA::Client->new(apikey => 'foo', apisecret => 'bar');
```

# DESCRIPTION

[OpenQA::Client](http://os-autoinst.github.io/openQA/md-docsOpenQA::Client) inherits from [Mojo::UserAgent](http://os-autoinst.github.io/openQA/md-docsMojo::UserAgent). It
automatically sets the correct authentication headers if API key and
secret are available.

API key and secret can either be set manually in the constructor, via
attributes or read from a config file. [OpenQA::Client](http://os-autoinst.github.io/openQA/md-docsOpenQA::Client)
tries to find a config file in $OPENQA\_CONFIG,
~/.config/openqa/client.conf or /etc/openqa/client.conf and reads
whatever comes first.

See [Mojo::UserAgent](http://os-autoinst.github.io/openQA/md-docsMojo::UserAgent) for more.

# ATTRIBUTES

[OpenQA::Client](http://os-autoinst.github.io/openQA/md-docsOpenQA::Client) implmements the following attributes.

## apikey

```perl
my $apikey = $ua->apikey;
$ua        = $ua->apikey('foo');
```

The API public key

## apisecret

```perl
my $apisecret = $ua->apisecret;
$ua           = $ua->apisecret('bar');
```

The API secret key

# METHODS

## new

```perl
my $ua = OpenQA::Client->new(api => 'localhost');
my $ua = OpenQA::Client->new(apikey => 'foo', apisecret => 'bar');
```

Generate the [OpenQA::Client](http://os-autoinst.github.io/openQA/md-docsOpenQA::Client) object.

# CONFIG FILE FORMAT

The config file is in ini format. The sections are the host name of
the api.

```
[openqa.example.com]
key = foo
secret = bar
```

# SEE ALSO

[Mojo::UserAgent](http://os-autoinst.github.io/openQA/md-docsMojo::UserAgent), [Config::IniFiles](http://os-autoinst.github.io/openQA/md-docsConfig::IniFiles)
