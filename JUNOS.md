## General Info

Juniper "JunOS" is a really popular platform, especially amid the service provider fellas. It is the first platform Thymus supported. The core logic of the application is built around the navigational principles of this platform. So, engineers who know JunOS are especially beneficial from that fact.

## Core Concepts

> Thymus **does not** support the co-called set-view!

JUNOS has a hierarchical configuration structure. This structure is quite similar to the JSON format. The Thymus navigation system defines two important elements: a section, and a stub. Every section ends with the "{" symbol and **can** be used for navigation. You can use a name of a section or a path constructed with names to reach some place of the configuration (tree). Sections could be considered as branches of a tree. Every stub ends with the ";" symbol and **can not** be used for navigation. Stubs are leaves of a branch.

Take a look at the next pseudo-configuration:

```
interfaces {
    xe-0/0/0 {
      description "IFD #1";
    }
}
```

Here we have the two sections and one stub element (description). Please note that the sections have hierarchical relations: the `xe-0/0/0` is inside the `interfaces`. Each section has a path attribute. The `interfaces` section has itself as a path because it belongs to the root of the tree. The `xe-0/0/0` has a path of `interfaces+xe-0/0/0` (the "+" is an example delimiter, Thymus uses another). These paths are used as input for navigation commands that will be described later. The stub does not have a path (i.e., it inherits the parent's path).

### Heuristics

Thymus supports some heuristics mechanism for navigation. The application understands two notations for the IFD and IFL pair. You can visit or display either the `xe-0/0/0 unit 0` or `xe-0/0/0.0` configuration. The auto-complete is also supported for both cases. 

## Commands

Thymus uses the same set of commands that JUNOS does, and some additional ones.

* `show` is one of the most popular commands. It shows a configuration of the current section, or whole the file if the section is root (top). It also supports an argument with the relative path: `show interfaces lo0.0` from the root, or `show lo0.0` from the "interfaces" section.
* * A special argument for the command is the "version" or "ver". Thymus pays attention to this stub and saves it separately. As a side effect of this, you can display the version of the configuration with one simple command.
* `go` is the next of the most popular commands. It requires a path as its only argument. For example, to reach the BGP section is just `go protocols bgp` from the top.
* `top` returns you to the root of the tree.
* * `top show` shows the whole configuration from any section.
* * `top show path` shows the configuration of the section reachable by the path argument (e.g., `top show interfaces lo0.0`).
* * `top go path` allows a user to change the section from any other by the path argument.
* `up` command without any arguments returns a user from the section to its parent. The command supports a number of sections to return. If the number is larger than the possible depth, the `up` works as the `top`.
* * `up show` allows a user to do a negative lookahead, but it does not support any additional arguments for the `show` part.






