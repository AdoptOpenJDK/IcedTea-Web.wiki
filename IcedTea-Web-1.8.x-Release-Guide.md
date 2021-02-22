# IcedTea-Web 1.8.x is now released via GitHub Actions.

In order to cut a new release, you must first update the codebase. See [this commit](https://github.com/AdoptOpenJDK/IcedTea-Web/commit/620b7075144569c19c1506f5c01b4dc9ca62bce2) as an example of how to do this.

Once the codebase is ready for release follow the below steps:

The following [workflow](https://github.com/AdoptOpenJDK/IcedTea-Web/blob/1.8/.github/workflows/build.yml) is used to trigger this

1. Navigate to the [Actions Tab](https://github.com/AdoptOpenJDK/IcedTea-Web/actions?query=workflow%3ABuild)
2. Trigger the Build workflow with the following parameters:

![](https://user-images.githubusercontent.com/20224954/108193578-86804980-710d-11eb-84fa-d7c1e464c686.png)

When run this then creates a draft release:

![Screenshot 2021-02-17 at 10 57 54](https://user-images.githubusercontent.com/20224954/108194834-fe9b3f00-710e-11eb-8003-5772ca5af6a8.png)

Once the build has completed, it will upload the artefacts to the release:

![Screenshot 2021-02-19 at 11 34 11](https://user-images.githubusercontent.com/20224954/108499565-63d56880-72a6-11eb-9805-48ec85115523.png)

For now, I've left the final step of publishing the draft release as manual (I figured it would be a good way of checking the release and adding any release notes etc. We can automate that part too if required though).

3. Click `Edit draft`, add any release notes and then click the green `Publish Release` button to make the release public.


# Update the website
Add the new release to the icedtea-web page here: https://github.com/AdoptOpenJDK/openjdk-website/blob/master/src/handlebars/icedtea-web.handlebars