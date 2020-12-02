State machine diagrams for collections and works live in the application repository:

**NOTE**: To keep these up to date, run the following command and commit the resulting changes whenever the state machines change:

```shell
$ bin/rake state_machines:draw CLASS=Work,Collection FORMAT=svg
```

Once your PR is merged, the following linked diagrams below should automatically update on the next page refresh.

# Collections

[[https://raw.githubusercontent.com/sul-dlss/happy-heron/main/doc/state_machines/Collection_state.svg|alt=Collections]]                          

# Works

[[https://raw.githubusercontent.com/sul-dlss/happy-heron/main/doc/state_machines/Work_state.svg|alt=Works]]

