### Installation

Add "flexible_permissions" to INSTALLED_APPS:

```
    INSTALLED_APPS = (
        ...
        'flexible_permissions',
    )
```

Run `python manage.py migrate` to create the models.

### Definitions

Reading this section will make the configuration section much easier. There are a few key terms to know.

- A **Target** is any Django model. Flexible Permissions uses generic foreign keys, so all a Target needs is an id.
- An **Agent** is any Django model to which you want to grant permissions. This probably will include User and Group, but it can include anything. A model can be a Target and Agent at the same time.
- An **Action** is a label that is checked when permissions are enforced. These can be anything; consistent usage is up to you. 
- A **Role** is a label mapped to a number of actions. Multiple roles may be mapped to the same action. The reason for the distinction is that it's easy to consider Agents from a Role's perspective, while it's easier to consider application permission checks from the perspective of an Action.
- A **Permission** is a mapping between a Role, an Agent, and a Target that grants access to all Actions associated with that Role to the Agent for the Target. Agent may be omitted to indicate that all Agents have access to that permission.
- A **Relation** is 


### Configuration

Out of the box, Flexible Permissions does very little. It is a configuration-heavy package, but it's well worth it. Configuration has the following aspects:

- Registering action/role mappings
- Registering agents and how each kind of agent is related to other agents.
- Registering relations between target objects

### Caveats

left joins

### Development

To release a new version, run:

```
rm -r dist
python setup.py sdist
twine upload dist/*
```

