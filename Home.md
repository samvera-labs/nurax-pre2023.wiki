# Welcome to the nurax wiki!

Nurax provides a minimal application wrapper around the Hyrax gem to allow testers and others to see the core functionality of the gem.  Nurax provides two work types in the repository: "Generic Work" and "Image".

Generally, Nurax is deployed on updates to the master branch of [Hyrax](https://github.com/samvera/hyrax), however nurax may also be deployed by selected project team members using:  
`cap travis deploy`
Other typical Capistrano tasks are also available, notably:  
`cap travis sidekiq:start` and/or `cap travis sidekiq:restart`

You can view the status of background jobs processed by sidekiq by visiting https://nurax.curationexperts.com/sidekiq