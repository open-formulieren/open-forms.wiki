# Frequently Asked Questions

## I'm looking to use NL Design System with my $framework of choice, can I do that?

We see that a number of organizations are implementing their re-usable components as part of adapting NL Design System, and it's a logical desire to be able to re-use those components with Open Forms. **Unfortunately, this is not easily done**. Open Forms builds on top of [Formio.js](https://formio.github.io/formio.js/), which has their own component system independent from any existing libraries or frameworks such as React, Angular, Vue.js, Ember.js...

Formio.js has _a lot_ of features, and implementing all of these in React components would be a daunting task. Ultimately, vanilla Formio.js is build on top of Embedded JS templates (from the lodash library, it seems) which is a very different approach from popular libraries/frameworks. Markup (the actual HTML), UX and styling are far more decoupled in Formio.js than, say, React where components are rather the units combining those three.

_If_ you really want to explore this, it is probably technically possible and the [custom components](https://formio.github.io/formio.js/app/examples/customcomponent.html) example is probably the best step. Note that if you defer the rendering to React, you would still have to come up with a way to emit all the relevant Formio.js events back to the parent component(s).

Another approach is to stick to Formio.js templates, but use custom web components instead. This would probably be the most viable approach.