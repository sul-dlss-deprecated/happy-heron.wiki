State machine diagrams for collections and works live in the application repository. **NOTE**: To keep these up to date, run the following command and commit the resulting changes whenever the state machines change:

```shell
$ bin/rake state_machines:draw CLASS=WorkVersion,CollectionVersion FORMAT=svg
```

Once your PR is merged, the linked diagrams below should automatically update on the next page refresh.

# Collection Versions

[[https://raw.githubusercontent.com/sul-dlss/happy-heron/main/doc/state_machines/CollectionVersion_state.svg|alt=CollectionVersions]]                          

# Work Versions

[[https://raw.githubusercontent.com/sul-dlss/happy-heron/main/doc/state_machines/WorkVersion_state.svg|alt=WorkVersions]]

