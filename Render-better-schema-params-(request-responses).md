This method must be added to `/node_modules/widdershins/lib/common.js` in the repository you're exporting the schema from (e.g. Clientela)

Remember to add it to the exports list as well.

<details>
  <summary>View code</summary>
  This method is fired in `parameters.def` and `responses.def`.
  <pre>
    function getBetterResponses(schema) {
      let result = [];

      function builder(attr, depth = 0) {
      let { schema = {}, type = schema.type || schema.originalType, name = "body" } = attr;

          result = [
            ...result,
            { name, type, depth, description: schema.description },
          ];
          depth++;

          switch (type) {
            case "object":
                const properties = schema.properties ? schema.properties : schema.schema ? schema.schema.properties : {};
                Object
                    .entries(properties)
                    .forEach(([key, _schema]) => {
                    if (!_schema.type) {
                        _schema = {
                            ..._schema.allOf[0],
                            description: _schema.description
                        };
                    }
                    const attr = { schema: _schema, name: key };
                    builder(attr, depth, result);
                });
              break;
            case "array":
                Object
                    .entries(schema.items.properties)
                    .forEach(([key, _schema]) => {
                    if (!_schema.type) {
                        return builder({
                            name: key,
                            schema: {
                                properties: _schema.allOf[0].properties,
                                type: "object",
                                name: key,
                                description: _schema.description
                            },
                            type: "object",
                        }, depth);
                    } else if (_schema.allOf) {
                        _schema.allOf.forEach((_schema) => {
                            builder({ schema: _schema, name: schema.name }, depth, result);
                        });
                        return;
                    }
                    builder({ schema: _schema, name: key }, depth, result);
                });
                break;
            default:
              // Primitive schemas
              if (schema.allOf) {
                // console.log(name, ":", type, schema);
                schema.allOf.forEach((_schema) => builder({ schema: _schema }, depth - 1, result));
              }
          }

          return result;

      }
      builder({ schema }, 0);
      return result;
    }
  </pre>
</details>
