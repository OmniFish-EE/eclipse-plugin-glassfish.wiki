The [OmniFish tools for Eclipse GlassFish entry](https://marketplace.eclipse.org/content/omnifish-tools-eclipse-glassfish#details) in Eclipse Marketplace is linked to the files in the [release-artefacts](https://github.com/OmniFish-EE/eclipse-plugin-glassfish/tree/release-artefacts/) branch. To update the plugin in the Eclipse Marketplace, it's enough to update the [latest](https://github.com/OmniFish-EE/eclipse-plugin-glassfish/tree/release-artefacts/repository/latest) directory.

Here's how to release a new version of the plugin:

1. Ensure you can build locally:

```
mvn clean install
```

2. Set the new version

Set the version of Maven artifacts to $VERSION:

```
mvn --non-recursive -DnewVersion=$VERSION -DprocessAllModules=true versions:set
```

Then edit these files to set the version there:

* Set `version` in [features/org.glassfish.eclipse.tools.server.feature/feature.xml](https://github.com/OmniFish-EE/eclipse-plugin-glassfish/blob/main/features/org.glassfish.eclipse.tools.server.feature/feature.xml)
* Set `version` in [releng/org.glassfish.eclipse.update/category.xml](https://github.com/OmniFish-EE/eclipse-plugin-glassfish/blob/main/releng/org.glassfish.eclipse.update/category.xml)
* Set `Bundle-Version` in [bundles/org.glassfish.eclipse.tools.server/META-INF/MANIFEST.MF](https://github.com/OmniFish-EE/eclipse-plugin-glassfish/blob/main/bundles/org.glassfish.eclipse.tools.server/META-INF/MANIFEST.MF)

3. Run the build again

```
mvn clean install
```

The Eclipse plugin files will be created in `releng/org.glassfish.eclipse.update/target/repository`

4. Checkout the `release-artefacts` branch in a separate project and copy the files in the `repository` directory to the [repository](https://github.com/OmniFish-EE/eclipse-plugin-glassfish/tree/release-artefacts/repository) directory - into a new directory with version name, and replace the files in the `latest` directory:

![image](https://github.com/user-attachments/assets/f4a19abb-8872-4451-bb22-518e56289881)

5. Commit the changes in the `main` branch

6. Create a new tag from the changes in the `main` branch and turn it into a release in Github