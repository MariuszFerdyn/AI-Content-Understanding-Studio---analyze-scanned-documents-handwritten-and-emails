# AI Content Understanding Studio

Step-by-step guide to understanding scanned documents, handwritten statements, and emails with Azure Content Understanding.

Enterprise processes start with unstructured content: documents, images, audio, video, and email. Before AI agents can act, this content must be understood and structured. This workflow uses Azure Content Understanding to extract and classify business information, then route it for automated processing or human review.

This guide is based on [LAB664: Build agentic document workflows with Content Understanding](https://github.com/MariuszFerdyn/ignite26-LAB664), created for Microsoft Ignite 2026. Follow the [complete lab instructions](https://github.com/MariuszFerdyn/ignite26-LAB664/blob/main/instructions/lab.md) in its provisioned lab environment.

## Step-by-step workflow

1. **Prepare the lab environment.** Use the provisioned LAB664 environment and sign in to Azure. Follow the lab's setup instructions to prepare the workbench and its optional policy-search resources.
2. **Explore prebuilt analyzers.** In [Content Understanding Studio](https://contentunderstanding.ai.azure.com/discover), try Layout to inspect document text and structure, then compare its output with the Invoice analyzer's named fields and confidence scores.
3. **Build a repair analyzer.** In Studio's Build area, create a custom extraction schema for repair estimates. Include vehicle, VIN, and odometer fields, then test and build the analyzer.
4. **Build a statement analyzer.** Create fields for facts explicitly stated in a statement, and generated fields for grounded summaries. Test it with both the handwritten statement and a typed email; check source highlights and leave unstated values unset rather than guessing.
5. **Classify and split document packets.** Create a classification analyzer that identifies document types and separates multi-page packets into individual documents. Test it on the sample packets and verify categories and page ranges.
6. **Route documents for extraction.** Configure the packet analyzer to send each document type to the appropriate custom or prebuilt analyzer. Test the routes and inspect extracted fields against their source documents.
7. **Review confidence and validation.** In the Insurance Workbench app, inspect extracted values, confidence scores, and source links. Use confidence and business rules to identify results that need review; send uncertain or inconsistent results to a human instead of treating them as verified facts. Improve and rerun an analyzer when a validation check reveals an extraction issue.
8. **Optionally check policy evidence.** Use the workbench's policy checks to compare claim facts with retrieved policy evidence, inspect the source documents, and ask the agent follow-up questions.

The workbench is a separate application in the companion lab repository. See its [README and setup instructions](https://github.com/MariuszFerdyn/ignite26-LAB664#-getting-started) for environment requirements and launch steps.
