# List of Hook Ideas

See issue [#183](https://github.com/sh4nks/flaskbb/issues/183). It's easier to have them here instead of somewhere in the comments.

- [x] Register blueprints -- return a list of blueprints to register
- [x] Register template hooks -- probably a bit related to ``register_admin_panels`` and ``register_user_dropdown``. Like [this](https://github.com/sh4nks/flaskbb/blob/master/flaskbb/templates/layout.html#L73) one.
- [x] Register Jinja2 stuff -- filters, tests, etc. I'd imagine this'll probably be pretty low on the prioritization though
- [x] Register command -- return a list to register into the CLI
- [x] Register models -- return a list of models for things like migrations
- [ ] Topic create -- probably one for pre and one for post
- [ ] Post create -- probably one for pre and one for post
- [ ] Register shell context -- return a list to register into the default shell context
- [ ] Register tasks -- return a list of things to register as celery tasks
- [ ] Register auth handlers -- maybe separate hooks for actual handlers and post handlers to support the MFA flow that was proposed a while back
- [ ] Register WSGI middleware
- [ ] We'll probably want hooks for placing registered blueprints into the UI. e.g. `register_admin_panels`, `register_user_dropdown` etc
- [ ] Private Messages -- probably one for pre and one for post

from @djsilcock:
* Should be able to to modify the way that posts are displayed either by a before/after or some kind of hookwrapper (eg: inline attachments)
* Should be able to add buttons to the post edit box (eg: add attachment 'paperclip' icon)
* Should be able to intercept/modify/independently validate the forms displayed (eg for polls etc, or to customise the registration screen) - some of this can be done with various AJAX tricks and intercepting the submit button, but it's a bit less than ideal)