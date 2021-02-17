# IcedTea-Web 1.8.x is now released via GitHub Actions.

The following [workflow](https://github.com/AdoptOpenJDK/IcedTea-Web/blob/1.8/.github/workflows/build.yml) is used to trigger this

1. Navigate to the [Actions Tab](https://github.com/AdoptOpenJDK/IcedTea-Web/actions?query=workflow%3ABuild)
2. Trigger the Build workflow with the following parameters:

![](https://user-images.githubusercontent.com/20224954/108193578-86804980-710d-11eb-84fa-d7c1e464c686.png)

When run this then creates a draft release:

![Screenshot 2021-02-17 at 10 57 54](https://user-images.githubusercontent.com/20224954/108194834-fe9b3f00-710e-11eb-8003-5772ca5af6a8.png)

Once the build has completed, it will upload the artefacts to the release:

<img width="1162" alt="Screenshot 2021-02-17 at 12 15 36" src="https://user-images.githubusercontent.com/20224954/108203028-d9f89480-7119-11eb-8cd4-ec5d776e80a4.png">

For now, I've left the final step of publishing the draft release as manual (I figured it would be a good way of checking the release and adding any release notes etc. We can automate that part too if required though.

3. Click `Edit draft`, add any release notes and then click the green `Publish Release` button to make the release public.