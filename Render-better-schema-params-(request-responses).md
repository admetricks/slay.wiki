- This method must be added to `/node_modules/widdershins/lib/common.js` in the Clientela's doc folder (`/clientela/docs`) 
  - It's ugly, but it works. Should be optimized for readability
  - Remember to add the method to the module exports in the same `common.js` file.
  - [ ] TODO: monkeypatch this file and upload it as a separate folder (to avoid depending on a local file only)
  - [ ] TODO: Automate this export process with GitHub Actions (e.g.: push to Clientela master triggers and export and copy to Slay)

<details>
  <summary>getBetterResponses method</summary>
  
  This method is fired in the `parameters.def` and `responses.def` templates (see /clientela/docs).
  
  <pre>
    /**
    * @method
    * @description Return a better representation of the schema,
    * which includes flattening each into a 1-dim array 
    * @returns endpoint[]
    */
    function getBetterResponses(schema, isRequestSchema) {
      let result = [];
      let requiredParams = [];

      function builder(attr, depth = 0) {
        const _getRequiredParams = (attr) => {
          const { schema = {}, items } = attr;
          if (schema.required) {
            return schema.required;
          } else if (items) {
            return items.required;
          } else if (Array.isArray(attr.required)) {
            return attr.required;
          }
          return [];
        };

        const {
          name = "body",
          schema = {},
          type = schema.type || schema.originalType,
        } = attr;

        requiredParams = [...requiredParams, ..._getRequiredParams(schema)];

        result.push({
          depth,
          description: schema.description,
          name,
          type,
        });

        depth++;

        switch (type) {
          case "object":
            const properties = schema.properties
              ? schema.properties
              : schema.schema
              ? schema.schema.properties
              : {};

            Object.entries(properties).forEach(([key, param]) => {
              if (!param.type) {
                param = {
                  ...param.allOf[0],
                  description: param.description,
                };
              }
              const attr = { schema: param, name: key };
              builder(attr, depth);
            });
            break;
          case "array":
            Object.entries(schema.items.properties).forEach(([key, property]) => {
              if (!property.type) {
                return builder(
                  {
                    name: key,
                    schema: {
                      description: property.description,
                      name: key,
                      properties: property.allOf[0].properties,
                      type: "object",
                    },
                    type: "object",
                  },
                  depth
                );
              } else if (property.allOf) {
                property.allOf.forEach((param) => {
                  builder({ schema: param, name: schema.name, required }, depth);
                });
                return;
              }

              builder({ schema: property, name: key }, depth);
            });
            break;
          default:
            // Primitive schemas
            if (schema.allOf) {
              schema.allOf.forEach((primitive) => {
                builder({ schema: primitive }, depth - 1);
              });
            }
        }
        return result;
      }

      function markRequiredParams(paramList = []) {
        return paramList.map((param) => ({
          ...param,
          required: requiredParams.includes(param.name),
        }));
      }

      const queryParams = Array.from(schema).filter(
        (param) => param.in === "query"
      );

      if (queryParams.length) {
        result = queryParams;
      } else {
        schema = isRequestSchema ? schema[0] : schema;
        builder({ schema }, 0);
      }

      return markRequiredParams(result);
    }
  </pre>
</details>