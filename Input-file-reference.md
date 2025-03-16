The input file describes the problem to solve.

# Format
It follows the HOCON format, and should be in UTF-8.

The root element of the problem is `gaston`. See each subcategory in the following section. See the example at the end to see how it all fits together.

# Categories

## Settings

This category contains global settings. All fields are optional. The root element is `settings`.

### Default values

These settings define default values for the rest of the problem.

- `default-max-topics-per-slot`: Max number of topics per slot (default is no limit).
- `default-min-persons-per-topic`: Minimum number of persons per topic, can be overridden on specific topics. Default is `1`.
- `default-max-persons-per-topic`: Maximum number of persons per topic, can be overridden on specific topics. Default is `10`.

### Absences

If a person is absent on part of the slots, how should the score be calculated?
- Without any adjustment, they will usually have lower scores, as they are missing opportunities to be on wished topics. This will lead to them having a higher % of wished topics on the slots they are present.
- On the other hand, we can adjust their total score, to make them have the same score as someone present on all slots when they are fully satisfied: `real-score = base-score * total-slots-count / (total-slot-counts - absent-slot-counts)`. With this adjustment, a person is only present on 4 slots and are granted 2 wishes they valued at 1, they should have the same score as someone present on 6 slots and granted 3 wishes they valued at 1.

The `absence-adjustment-factor` controls this behavior, by multiplying the count of absent slots. The new formula is therefore: `real-score = base-score * total-slots-count / (total-slot-counts - factor * absent-slot-counts)`.
- A value of 0 corresponds to the first behavior.
- A value of 1 corresponds to the second behavior. 
- With an intermediate value, people missing some slots have slightly better schedules. The reasoning is that if they're not here as much, they should at least enjoy the slots they are here.

The default value for the `absence-adjustment-factor` is 0.8.


### Unassigned persons

These settings define how to handle persons that are scheduled on no topic (on one or multiple slots). By default, it is not allowed. 

        - `unassigned`: A bunch of settings about how to handle unassigned persons (to be unassigned is to not be scheduled on any topic, on some slot). Default is no not allow it at all.
            - `allowed`: If true, Gaston will allow for people staying unassigned. Default is `false`.
            - `person-anti-preference`: Negative score attached to a person being unassigned. It's counted once for every slot when a person is unassigned. Default value is `-1000`.
            - `person-multiple-anti-preference`: Additional negative score attached if unassigned on multiple slots (in addition to the basic anti-preference). Useful if you want to make one unassignment acceptable, but not two. Default value is `0`.
            - `max`: On each slot, maximum number of persons who can be unassigned. Default is unlimited.
            - `min`: On each slot, minimum number of persons who can be unassigned (the idea being that enough unassigned persons can do something together). Default is `0`, i.e. no minimum.
            - `persons-anti-preference-scaling`: If present, this settings make the unassignment anti-preference scale with the number of forbidden entries of a person. The more topics are forbidden for them, the less impactful an unassignment will be. Default is none.
                - `forbidden-ratio-for-maximum`: For a person, if their ratio of forbidden topics to total topics reach this value, the unassignment anti-preference will be set to its maximum value below.Default is `75%`.
                - `maximum-anti-preference`: If a person has the maximum ratio of forbidden topics, their unassignment anti-preference. Default is `-1`.


### Others

- `status-display-interval`: How often you want to display new good schedules. You can write any time unit, for example: `20 seconds` or `30 minutes`, or abbreviate it as `20s` or `30m`. Default is `20 seconds`.
- `incompatibility-anti-preference`: Negative score for a person forced to share a topic with someone it would rather not. Default is `-1000`.


## Others

    - `tableSettings`: Settings for importing a table. Optional (leave that field out if you are not importing a table). See the *Importing a table* section below for details. 
    - `slots`: The slots on which to schedule, as an array of arrays of slots. The inner arrays contain the slots following each other directly (such as one in the morning and the other in the afternoon of the same day), so that mult-slot topics may be handled. The following lines describe the structure of one slot.
        - `name`: Name of the slot. Must be unique among slots.
        - `max-topics`: Maximum number of topics to schedule on this slot (e.g. because space as limited at that time).
    - `topics`: The topics to schedule. The following lines describe the structure of one topic.
        - `name`: Name of the topic. Must be unique among topics.
        - `min`: Minimum number of persons on a topic. Default is empty (will use the settings' value).
        - `max`: Maximum number of persons on a topic. Default is empty (will use the settings' value).
        - `occurrences`: How many sessions of the topic are possible. Default is `1`.
        - `duration`: How many consecutive slots the topic occupies. Default is `1`.
        - `slots`: An array of slot names on which the topic can be scheduled. Default is empty (can be scheduled on any slot).
        - `presence`: A score added for just having this topic present. Can be used to favor a topic, or to set a topic as to avoid if possible (with a negative score). Default is `0`.
        - `forced`: If `true`, this topic *must* be scheduled. Default is `false`.
    - `persons`: The persons to schedule. The following lines describe the structure of one person.
        - `name`: Name of the person. Must be unique among persons.
        - `weight`: A person with a higher weight counts more when calculating the global score. Specifically, that person's individual score will be divided by its weight, bringing them down and making the schedule optimizing more for them. Default is `1`.
        - `base-score`: You can add a starting value for this person's score. This is useful only in very specific situations. Default is `0`.
        - `absences`: An array of slot names on which this person is missing, and therefore cannot be scheduled. Default is empty.
        - `mandatory`: An array of topic names for which this person is mandatory: it must be present on those topics. Default is empty.
        - `forbidden`: An array of topic names for which this person is forbidden: it cannot be scheduled on those topics. Default is empty.
        - `incompatible`: An array of person names this person wish not to share a topic with. Default is empty.
        - `wishes`: A mapping of topic names to scores. The higher the score, the more that persons wishes to be on that topic. The scores will be rebalanced so that everyone has a 1000 points total (including person wishes, next line).
        - `personWishes`: A mapping of person names to scores. The higher the score, the more that persons wishes to be on a topic with the target person. The scores will be rebalanced so that everyone has a 1000 points total (including topic wishes, previous line).
        - `min-free-slots`: How many free slots (slots where the person's not assigned to anything) they want. Implies that `unassigned` persons are allowed in the settings. Note that free slots must be on different slots sub-list (different days).
    - `constraints`: Global constraints on the schedule.
        - `simultaneous`: An array of simultaneity constraints.
            - `topics`: An array of topics. Those topics must all be scheduled on the same slot, or not at all.
        - `exclusive`: An array of exclusivity constraints.
            - `topics`: An array of topics. A person can only be scheduled on one of these topics.

You can generate an input file with old default values with:
```
java -jar target/scala-2.12/gaston-assembly-0.2-SNAPSHOT.jar --generate-input
```


# Example

```hocon
gaston = {

  settings.default-max-topics-per-slot = 3

  slots = [
    [
      {
        "name": "D1-afternoon",
        "max-topics": 4
      }, {
        "name": "D1-evening"
      }
    ], [
      {
        "name": "D2-afternoon",
        "max-topics": 4
      }, {
        "name": "D2-evening"
      }
    ]
  ]

  persons = [
    {
      absences = ["D1-afternoon"]
      name = "Anatole"
      weight = 1.0
      mandatory = ["Gamma"]
      forbidden = ["Alpha"]
      wishes = {
        "Beta" = 10
        "Gamma" = 10
        "Delta" = 10
      }
    }
    {
      incompatible = ["Anatole", "Colin"]
      name = "Bernadette"
      weight = 1.0
      mandatory = ["Alpha"]
      wishes = {
        "Delta" = 10
      }
    }
    {
      absences = ["D1-afternoon", "D1-evening"]
      name = "Colin"
      weight = 1.5
      mandatory = ["Beta"]
      wishes = {
        "Alpha" = 1
        "Delta" = 10
      }
    }
    {
      name = "Dominique"
      weight = 1.5
      mandatory = ["Beta"]
      wishes = {
        "Alpha" = 1
        "Delta" = 10
      }
    }
    {
      name = "Eric"
    }
    {
      name = "Françoise"
    }
    {
      name = "Garfield"
    }
    {
      name = "Harley"
    }
  ]

  topics = [
    {
      max = 5
      name = "Alpha"
    }
    {
      max = 4
      min = 4
      name = "Beta"
    }
    {
      name = "Gamma"
    }
    {
      min = 5
      name = "Delta"
    }
    {
      max = 6
      min = 3
      name = "Epsilon"
    }
    {
      max = 6
      min = 3
      name = "Zeta"
      forced = true
    }
    {
      max = 6
      min = 3
      name = "Eta"
      presence = -100
    }
  ]

  constraints = {
    simultaneous = [
      {topics = ["Eta", "Zeta"]}
    ]
    exclusive = [
      {topics = ["Eta", "Zeta"]}
      {topics = ["Beta", "Gamma"], exemptions = ["Eric"]}
    ]
  }
}
```


