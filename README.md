# FIBRO Digital Ecosystem – Technical Assessment

## AASX Generation & Local Infrastructure

**Duration:** 3 hours  
**Assessment type:** Individual technical assessment

## 1. Objective

Your task is to take an existing Asset Administration Shell (AAS) in JSON format, generate an AASX package using the Eclipse BaSyx SDK, and deploy it to a locally hosted BaSyx server.

## 2. Provided Resources

You will receive:

- A JSON file containing a complete Asset Administration Shell with populated technical data.

## 3. Main Tasks

### Task 1 – Local BaSyx Infrastructure

Set up and run a local BaSyx server on your development machine using the **Eclipse BaSyx Starter Kit**.

Requirements:

- Configure and start the BaSyx infrastructure locally using Docker Compose.
- Run the BaSyx AAS Environment on port 8089.
- Make the generated AASX package available through the server.
- Verify that the Asset Administration Shell and its Technical Data submodel can be accessed through the REST API.
- Ensure that the server is accessible locally at `http://localhost:8089`.

#### Understanding the Infrastructure

You should be able to explain:

- What components are included in the BaSyx Server.
- What Docker containers you deployed and the purpose of each.
- What role the AAS Environment plays.
- How Docker port mapping makes the service accessible from your local machine.

**Expected deliverable:** A running local BaSyx infrastructure hosting the generated AASX package, with successful API access to the Asset Administration Shell and its Technical Data submodel.

### Task 2 – AASX Package Generation

Develop a short Python script using the Eclipse BaSyx SDK to convert the provided AAS JSON into an AASX package.

Requirements:

- Read and process the provided AAS JSON.
- Generate a valid AASX package.
- Preserve the existing AAS structure, submodels, and technical data.
- Ensure that the generated package contains the complete Asset Administration Shell.

**Expected deliverables:**

- Python script for AASX generation.
- Generated AASX package.

### Task 3 – REST API Integration

Develop a short Python script to communicate with your local BaSyx server using REST API requests.

Requirements:

- Send an HTTP request to upload the generated AASX package to the server.
- Verify that the upload was successful.
- Retrieve the relevant Asset Administration Shell or its submodel through the API.

**Expected deliverables:**

- Python script for REST API communication.
- Demonstration of successful upload and retrieval.

## 5. Final Deliverables

At the end of the assessment, you should provide:

1. Python script for AASX generation.
2. Generated AASX package.
3. Locally running BaSyx server hosting the package.
4. Python script for REST API communication.
5. Source code and relevant documentation in GitHub.
6. send your GitHub repo link to: [r.shatra@fibrort.com](r.shatra@fibrort.com)

Any completed bonus work should also be included.

## 7. Final Demonstration

Briefly demonstrate your solution and explain:

- Your implementation approach and architecture.
- How you generated the AASX package.
- How you configured and deployed the local BaSyx server.
- How you implemented the REST API communication.
- How you verified the integrity and accessibility of the AAS data.
- Technical challenges encountered and how you resolved them.
- What you would improve with additional development time.

**Good luck, and have fun building!**

FIBRO Rotary Tables  
Digital Ecosystem Team
