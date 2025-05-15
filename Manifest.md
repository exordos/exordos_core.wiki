An example of a simple manifest for an element.

```yaml
Name: FooElement
SchemaVersion: 1
Version: "0.0.1"

Requires:
  Core: [">= 0.0.0", "< 1.0.0"] 

Resources:
  Core.artifacts:
    controller:
      source: "https://github.com/orgs/infraguys/images/controller.img"
    template:
      source: "https://github.com/orgs/infraguys/templates/template.j2"

  Core.nodes:
    controller:
      cores: 1
      ram: 1024
      image: "{{RESOURCE.Core.artifacts.controller.image_uuid}}"
      node_type: "VM"

  Core.configs:
    controller_conf:
      path: "/etc/controller/controller.env"
      target:
        kind: "node"
        node: "{{RESOURCE.Core.nodes.controller.uuid}}"
      body:
        kind: "template"
        template: "{{RESOURCE.Core.artifacts.template.location}}"
        params:
          node_ip: "{{RESOURCE.Core.nodes.controller.ipv4}}"
      on_change:
        kind: "command"
        command: "systemctl restart controller.service"
```