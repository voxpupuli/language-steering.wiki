We have reached a minor crisis point with regards to dependency resolution. The Puppetfile resolver no longer resolves properly because it has an internal implicit `puppet` dependency. This means that OpenBolt projects no longer work properly and any tooling that uses the library resolves incorrect (usually old) dependencies.

For example, `puppet-prometheus` resolves a dependency on `puppet-archive-8.1.0` because `9.0` no longer includes a `puppet` requirement. See https://github.com/voxpupuli/puppet-archive/blob/master/metadata.json#L70-L75

## Possible solutions

These options are mostly _policy_ decisions. We can solve the technological problems with each solution, what we're deciding is what we want the behavior to be.

### Support both labels
 
I can add support for resolving `openvox` dependencies. This is the "proper" and accurate solution, but it means that modules that don't explicitly declare `openvox` support may not resolve correctly.

#### Soft fail to the other

We can support both labels, but if a module declares a requirement on the "wrong" implementation only, then internally load the other as if were the one required. This would attempt to resolve all dependencies accurately and fall back to a "best guess". It would still have a certain rate of inaccurate resolutions because version numbers are not going to be consistent.


### Make the labels aliases

This would resolve either `openvox` or `puppet` identically. This would resolve all `Puppetfiles` relatively accurately today, but as soon as the implementations begin to diverge in meaningful ways it will become more difficult to specify dependencies properly.

#### Maintain a feature map

Alias the labels like above, but also keep a map of which Puppet versions map to which OpenVox versions in light of the features they support. This is the most work and the most ongoing maintenance effort and I don't want to do it.


### Convince everyone to go back to a `puppet` requirement

Exactly the same problems as making the two labels aliases for one another.


### Confine to language specs instead

Rather than tracking which version of what implements the thing you want to use, you'd just key off the version of the language with that feature. This would be ideal but it's not looking like Perforce wants to participate and we don't seem to have someone with the time to steward the language steering committee anyway.


### Something else?

Do you have other ideas for this? Add them please.