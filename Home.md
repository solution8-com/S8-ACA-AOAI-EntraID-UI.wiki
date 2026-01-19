Welcome to the S8-ACA-AOAI-EntraID-UI wiki!


This is a writeup of the learnings during the ordeal of deploying this to azure in global tenant.

1. DO NOT USE AZURE CLI INTERACTIVELY IN GITHUB WORKFLOWS. THIS IS HIGHLY FRAGILE.
2. When building microsoft apps in the cloud, rely on service principals as authentication between github and zure. this requires app registrations to be set by an admin with rights above the contributor level within your assigned resource grop.
3. azd, which implicitly provisions or reconciles infrastructure and can trigger interactive prompts and permission checks that a CI principal cannot satisfy.
4. Do not use .devcontainer/Dockerfile for deployment; it’s for local dev environments.

Project Management
3. MAP OUT THE ENTIRE CLOUD ARCHITECTURE IN FULL, as a FLOWCHART, before DOING ANYTHING. This will save you countless hours. This require AGREEING on what will be built. If you sidestep this, you will burn through all the planned buffer times.
4. 