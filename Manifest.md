An example of a simple manifest for an element.

```yaml
Name: FooElement
SchemaVersion: 1
Version: "0.0.1"

Requires:
  Core: [">= 0.0.0", "< 1.0.0"] 

Resources:
  Core.Object.artifacts:
    Controller:
      source: "https://github.com/orgs/infraguys/images/controller.img"
    Template:
      source: "https://github.com/orgs/infraguys/templates/template.j2"

  Core.Compute.nodes:
    Controller:
      cores: 1
      ram: 1024
      image: "{{RESOURCE.Core.Object.artifacts.Controller.image_uuid}}"
      node_type: "VM"

  Core.Config.configs:
    ControllerConf:
      path: "/etc/controller/controller.env"
      target:
        kind: "node"
        node: "{{RESOURCE.Core.Compute.nodes.Controller.uuid}}"
      body:
        kind: "template"
        template: "{{RESOURCE.Core.Object.artifacts.Template.location}}"
        params:
          node_ip: "{{RESOURCE.Core.Compute.nodes.Controller.ipv4}}"
      on_change:
        kind: "command"
        command: "systemctl restart controller.service"
```
