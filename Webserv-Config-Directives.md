# Webserv Config Directives

- [Example Configuration](Webserv-Config-Directives#example-configuration)
- [Directives](Webserv-Config-Directives#directives)
	- [events](Webserv-Config-Directives#events)
	- [worker_connections](Webserv-Config-Directives#worker_connections)

## Example Configuration

```
worker_connections 128;

events {
	...
}

```

## Directives

### events

<pre>
Syntax: <b>events</b> ;
Default: 
Context: main
</pre>

### worker_connections

<pre>
Syntax: <b>worker_connections</b> ;
Default: 
Context: events
</pre>