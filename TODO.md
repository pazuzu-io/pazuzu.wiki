What's so cool you can add to Pazuzu?

- Add more to this list ;)
- [ ] Implement `update` command (https://github.com/zalando-incubator/pazuzu/wiki/CLI-commands-flow#update)
- [ ] Add support of Feature versions (TODO: link to draft specification)
- [ ] Implement more data providers. For now we have Git and PostgreSQL. It would be nice to have a direct integration with GitHub API. Also, accessing the pazuzu registry should be done via a StorageConnector, not using the deprecated file api.go.
- [ ] Expose pazuzus functionality as REST API and create a frontend which enables users to create dockerfiles graphically.
- [ ] Process Feature names in a case-insensitive way
- [ ] Optimize Dockerfile (remove extra `apt-get` calls if present, minimize number of layers and so on)
