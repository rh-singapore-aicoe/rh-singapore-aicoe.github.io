<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/readme-banner-dark.png">
    <img src="assets/img/readme-banner-light.png" width="100%" alt="Red Hat AI Center of Excellence, Singapore: AI infrastructure, agentic software delivery, and zero-trust security">
  </picture>

  <h1>Red Hat AI Center of Excellence (CoE), Singapore</h1>

  <p><strong>We design, validate, and share open source patterns that help organizations run AI securely and at scale on Red Hat platforms, from GPU infrastructure to autonomous agents.</strong></p>

  <p>
    <a href="#featured-projects"><strong>Featured projects</strong></a>
    &nbsp;·&nbsp;
    <a href="#resources-and-references">Resources</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/rh-singapore-aicoe">GitHub organization</a>
  </p>
</div>

---

## Contents

- [Focus areas](#focus-areas)
- [Featured projects](#featured-projects)
- [Resources and references](#resources-and-references)
- [Get involved](#get-involved)

## Focus areas

<table>
  <tr>
    <td width="50%" valign="top"><strong>AI infrastructure</strong><br>Platforms for serving and operating AI models on enterprise GPU hardware with Red Hat OpenShift AI.</td>
    <td width="50%" valign="top"><strong>Agentic software delivery</strong><br>Spec-driven, agent-assisted development workflows that take ideas from issue to reviewed pull request.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>Zero-trust security</strong><br>Workload identity, secrets management, and policy enforcement for AI workloads and autonomous agents.</td>
    <td width="50%" valign="top"><strong>Validated patterns</strong><br>Reproducible, GitOps-driven reference architectures that anyone can deploy, test, and extend.</td>
  </tr>
</table>

## Featured projects

### [zero-trust-maas](https://github.com/rh-singapore-aicoe/zero-trust-maas)

The converged pattern behind the AI CoE lab: model-serving infrastructure, agentic delivery platforms, and zero trust for agents, all in one place.

- Core infrastructure for running AI models on HPE and NVIDIA DGX systems
- Platform services for agentic software delivery with fullsend
- Zero-trust principles applied to AI agents
- Architecture captured as executable specs with Spec Kit

### [layered-zero-trust](https://github.com/rh-singapore-aicoe/layered-zero-trust)

The Layered Zero Trust Validated Pattern shows Zero Trust capabilities across Red Hat's portfolio in a reproducible, layer-by-layer way.

- GitOps bootstrap with OpenShift GitOps (Argo CD) and the Validated Patterns Operator
- Secure foundations: certificate management, compliance scanning, and runtime security
- Workload identity (SPIFFE/SPIRE), secrets (Vault + ESO), and authentication (Keycloak)
- Optional secure software supply chain with Trusted Artifact Signer and Pipelines

[Browse all repositories in the organization →](https://github.com/orgs/rh-singapore-aicoe/repositories)

## Resources and references

#### Red Hat AI

- [Red Hat AI portfolio](https://www.redhat.com/en/products/ai): products for building, tuning, and serving AI across the hybrid cloud
- [Red Hat OpenShift AI](https://www.redhat.com/en/products/ai/openshift-ai): an MLOps platform for training, serving, and monitoring models
- [Red Hat Enterprise Linux AI](https://www.redhat.com/en/products/ai/enterprise-linux-ai): a foundation-model platform for developing and running LLMs

#### Patterns and platforms

- [Validated Patterns](https://validatedpatterns.io/): GitOps-based, tested reference architectures
- [Layered Zero Trust pattern](https://validatedpatterns.io/patterns/layered-zero-trust/): documentation for the pattern we contribute to
- [Red Hat OpenShift](https://www.redhat.com/en/technologies/cloud-computing/openshift): the application platform our patterns run on

#### Zero-trust security

- [What is zero trust?](https://www.redhat.com/en/topics/security/what-is-zero-trust): Red Hat's introduction to zero-trust architecture
- [SPIFFE and SPIRE](https://spiffe.io/): open standards for workload identity

#### Agentic development

- [What is agentic AI?](https://www.redhat.com/en/topics/ai/what-is-agentic-ai): Red Hat's overview of AI agents
- [fullsend](https://github.com/fullsend-ai/fullsend): agentic workflows for triage, coding, and review on GitHub
- [GitHub Spec Kit](https://github.com/github/spec-kit): a toolkit for spec-driven development

## Get involved

Questions, ideas, or want to collaborate on a pattern? Start a conversation on GitHub.

- [Open an issue](https://github.com/rh-singapore-aicoe/rh-singapore-aicoe.github.io/issues) in this repository
- [Follow the organization](https://github.com/rh-singapore-aicoe) for new projects

---

<sub>© 2026 Red Hat, Inc. Content is licensed under the [Apache License 2.0](LICENSE). Red Hat and the Red Hat logo are trademarks or registered trademarks of Red Hat, Inc. in the U.S. and other countries, and are not covered by the Apache License 2.0.</sub>

<sub>Designed with [GitHub Spec Kit](https://github.com/github/spec-kit) (spec-driven development).</sub>
