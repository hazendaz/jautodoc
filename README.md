# JAutodoc Eclipse Plugin
See [JAutodoc](https://marketplace.eclipse.org/content/jautodoc)

# Retiring my fork
My fork originally existed to attempt to move this into a maven build so that I could explore an jautodoc-maven-plugin.
However it became increasingly evident that wrapping an eclipse plugin to produce a maven plugin was wrong way to do it as a workspace was required.
Subsequently in the years, eclipse has produced most of their own jars for central and I was able with help of AI produce a fully working maven
plugin with only inspiration from this original code line that I further can stay close to all releases from eclipse and avoid pitfalls this
eclipse plugin has.  You can find that plugin at hazendaz/jautodoc-maven-plugin.
