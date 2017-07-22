**StoryLine.Utils** provides the following actions:
* `AddArtifact` allows developer to add custom artifact to actor's artifact collection.
* `Transform` allows transformation of artifact into artifact of other type.
* `Wait` waits for specified period of time. This option is useful if certain operation doesn't happen as immediate result of previous action.

## AddArtifact
In certain cases it's required to add artifact in the middle of test scenario. In order to support use case `AddArtifact` action is expected to be used. Here is example of usage:

```c#
            Scenario.New()
                .Given()
                .HasPerformed<CreateTransaction>(x => x
                    .Status("Op"))
                .HasPerformed<AddArtifact, TransactionDocument>((x, t) => x
                    .Value(CreateRefundRequest(t)))
                 ....
                .Run();
```