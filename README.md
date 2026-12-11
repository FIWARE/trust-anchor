<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [trust-anchor](#trust-anchor)
  - [Overview](#overview)
  - [Installation](#installation)
  - [Values](#values)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# trust-anchor

A minimal **Trust Anchor** for a FIWARE Data Space, packaged as a
[Helm umbrella chart](https://helm.sh/docs/howto/charts_tips_and_tricks/#complex-charts-with-many-dependencies).

It publishes a **Trusted Issuers Registry (TIR)**, which every participant's verifier queries, backed
by its own database, and keeps the **Trusted Issuers List API (TIL)** — used to register participants
— inside the cluster. It is the trust anchor used by the local Minimum Viable Dataspace of the
[data-space-connector](https://github.com/FIWARE/data-space-connector).

With `consentManagement.enabled`, the chart also runs the authority side of consent management: the
[dsc-consent-manager](https://github.com/SEAMWARE/dsc-consent-manager) on the chart's Zalando Postgres,
a `consent-facade` as its contract service, and NetworkPolicies isolating both. See
[Consent Management](https://github.com/FIWARE/data-space-connector/blob/main/doc/CONSENT_MANAGEMENT.md).

This project is part of [FIWARE](https://www.fiware.org/). For more information check the FIWARE
Catalogue entry for [Security](https://github.com/FIWARE/catalogue/tree/master/security).

| :dart: [Roadmap](doc/ROADMAP.md) | :hand: [Contributing](doc/CONTRIBUTING.md) |
|---|---|

## Overview

This chart was split out of the `data-space-connector` umbrella, where it previously lived under
`charts/trust-anchor`. It is still published with the **same coordinates**, so existing consumers do
not change anything.

Dependencies:

| Chart | Repository |
|---|---|
| `trusted-issuers-list` | `https://fiware.github.io/helm-charts` |
| `postgres-operator` | `https://opensource.zalando.com/postgres-operator/charts/postgres-operator` |
| `consent-facade` | `oci://quay.io/fiware/helm-charts` |
| `dsc-consent-manager` | `oci://quay.io/fiware/helm-charts` |

## Installation

The chart is published as an OCI artifact at `oci://quay.io/fiware/helm-charts/trust-anchor`:

```bash
helm install trust-anchor oci://quay.io/fiware/helm-charts/trust-anchor \
  --namespace trust-anchor --create-namespace \
  -f charts/trust-anchor/examples/trust-anchor.yaml
```

Before installing, an ingress controller, cert-manager with a ClusterIssuer and the Zalando Postgres
operator must already run in the cluster. See the reference example at
[`charts/trust-anchor/examples/trust-anchor.yaml`](charts/trust-anchor/examples/trust-anchor.yaml) and
replace every `<placeholder>`.

<!-- BEGIN HELM DOCS -->


## Values

<table>
	<thead>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>consent-facade.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
false
</pre>
</td>
			<td>deploy the consent-facade. The authority runs it; a deployment that only needs the consent-manager leaves it off.</td>
		</tr>
		<tr>
			<td>consent-facade.fullnameOverride</td>
			<td>string</td>
			<td><pre lang="json">
"consent-facade"
</pre>
</td>
			<td>keep the resource names stable (`consent-facade` rather than `<release>-consent-facade`): the consent-manager, the provider's consent-plugin and the owner-resolver all address it by that name.</td>
		</tr>
		<tr>
			<td>consent-manager.config.contractServiceUrl</td>
			<td>string</td>
			<td><pre lang="json">
"http://consent-facade:8080"
</pre>
</td>
			<td>base url of the contract service the privacy notices are derived from: the consent-facade</td>
		</tr>
		<tr>
			<td>consent-manager.config.database.url</td>
			<td>string</td>
			<td><pre lang="json">
"jdbc:postgresql://postgres:5432/consent_manager"
</pre>
</td>
			<td>the `consent_manager` database of `managedPostgres` (cluster `postgres`)</td>
		</tr>
		<tr>
			<td>consent-manager.deployment.image.tag</td>
			<td>string</td>
			<td><pre lang="json">
"0.0.3"
</pre>
</td>
			<td>overrides the image tag, whose default is the dsc-consent-manager chart's appVersion</td>
		</tr>
		<tr>
			<td>consent-manager.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
false
</pre>
</td>
			<td>deploy the consent-manager. Requires `managedPostgres.enabled`.</td>
		</tr>
		<tr>
			<td>consent-manager.fullnameOverride</td>
			<td>string</td>
			<td><pre lang="json">
"consent-manager"
</pre>
</td>
			<td>keep the resource names stable (`consent-manager` rather than `<release>-consent-manager`): the authority gateway, the providers' consent-filter plugin and the setup Job address it by that name.</td>
		</tr>
		<tr>
			<td>consent-manager.nameOverride</td>
			<td>string</td>
			<td><pre lang="json">
"consent-manager"
</pre>
</td>
			<td>pins the `app.kubernetes.io/name` label both consent NetworkPolicies select</td>
		</tr>
		<tr>
			<td>consent-manager.secrets.existingSecret</td>
			<td>string</td>
			<td><pre lang="json">
"consent-manager-env"
</pre>
</td>
			<td>written by the setup Job (DB credentials, log-pseudonym and erasure keys, SMTP credentials); do not change</td>
		</tr>
		<tr>
			<td>consent-manager.signingKeys.secretName</td>
			<td>string</td>
			<td><pre lang="json">
"consent-manager-signing-keys"
</pre>
</td>
			<td>receipt signing key, written by the setup Job when `consentManagement.signingKey.generate`</td>
		</tr>
		<tr>
			<td>consentManagement</td>
			<td>object</td>
			<td><pre lang="json">
{
  "enabled": false,
  "networkPolicy": {
    "consentFacadePort": 8080,
    "consentManagerClients": [],
    "consentManagerManagementPort": 9090,
    "consentManagerPort": 8080,
    "enabled": true,
    "ingressController": {
      "namespace": "infra",
      "podLabels": {
        "app.kubernetes.io/name": "traefik"
      }
    },
    "metricsScrapers": []
  },
  "setup": {
    "activeDeadlineSeconds": 1800,
    "backoffLimit": 30,
    "image": "alpine/k8s:1.31.4",
    "jwkImage": "smallstep/step-cli:0.28.7",
    "priorityClassName": "",
    "rbac": {
      "create": true
    },
    "resources": {},
    "serviceAccount": {
      "annotations": {},
      "create": true,
      "name": ""
    },
    "ttlSecondsAfterFinished": 300
  },
  "signingKey": {
    "generate": true
  },
  "smtp": {
    "existingSecret": "",
    "passwordKey": "password",
    "userKey": "username"
  }
}
</pre>
</td>
			<td>-------------------------------------------------------------------------</td>
		</tr>
		<tr>
			<td>consentManagement.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
false
</pre>
</td>
			<td>should consent management be deployed</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.consentFacadePort</td>
			<td>int</td>
			<td><pre lang="json">
8080
</pre>
</td>
			<td>port the consent-facade listens on, used by its policy. Mirrors the consent-facade chart's own default.</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.consentManagerClients</td>
			<td>list</td>
			<td><pre lang="json">
[]
</pre>
</td>
			<td>further callers of the consent-manager API from other namespaces, e.g. a provider's APISIX running the consent-filter plugin. Each entry is `{namespace, podLabels}`.</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.consentManagerManagementPort</td>
			<td>int</td>
			<td><pre lang="json">
9090
</pre>
</td>
			<td>management port of the consent-manager (health, metrics), used by its policy when `consent-manager.deployment.containerPorts.management` is not readable. Admitted to `metricsScrapers` only.</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.consentManagerPort</td>
			<td>int</td>
			<td><pre lang="json">
8080
</pre>
</td>
			<td>port the consent-manager listens on, used by its policy when `consent-manager.deployment.containerPorts.http` is not readable.</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>create the isolation NetworkPolicies</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.ingressController.namespace</td>
			<td>string</td>
			<td><pre lang="json">
"infra"
</pre>
</td>
			<td>namespace of the ingress controller</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.ingressController.podLabels</td>
			<td>object</td>
			<td><pre lang="json">
{
  "app.kubernetes.io/name": "traefik"
}
</pre>
</td>
			<td>pod labels of the ingress controller</td>
		</tr>
		<tr>
			<td>consentManagement.networkPolicy.metricsScrapers</td>
			<td>list</td>
			<td><pre lang="json">
[]
</pre>
</td>
			<td>pods allowed to reach the consent-manager's management port, and nothing else: the Prometheus that scrapes `consent-manager.serviceMonitor`. Each entry is `{namespace, podLabels}`; empty leaves the management port closed to every pod.</td>
		</tr>
		<tr>
			<td>consentManagement.setup.activeDeadlineSeconds</td>
			<td>int</td>
			<td><pre lang="json">
1800
</pre>
</td>
			<td>seconds the Job may run, counted from its creation, so including the wait for the Zalando secrets and image pulls on a cold cluster; null removes the limit</td>
		</tr>
		<tr>
			<td>consentManagement.setup.backoffLimit</td>
			<td>int</td>
			<td><pre lang="json">
30
</pre>
</td>
			<td>container restarts before the Job gives up</td>
		</tr>
		<tr>
			<td>consentManagement.setup.image</td>
			<td>string</td>
			<td><pre lang="json">
"alpine/k8s:1.31.4"
</pre>
</td>
			<td>image running the setup script; needs kubectl, jq, base64 and head</td>
		</tr>
		<tr>
			<td>consentManagement.setup.jwkImage</td>
			<td>string</td>
			<td><pre lang="json">
"smallstep/step-cli:0.28.7"
</pre>
</td>
			<td>image generating the receipt signing key; needs `step`</td>
		</tr>
		<tr>
			<td>consentManagement.setup.priorityClassName</td>
			<td>string</td>
			<td><pre lang="json">
""
</pre>
</td>
			<td>priorityClassName of the Job's pod</td>
		</tr>
		<tr>
			<td>consentManagement.setup.rbac.create</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>create the Role and RoleBinding of the Job: `get` and `patch` on the two Secrets it owns, plus `create` on Secrets, which Kubernetes cannot scope by name. Switch off to grant those permissions yourself, see doc/CONSENT_MANAGEMENT.md.</td>
		</tr>
		<tr>
			<td>consentManagement.setup.resources</td>
			<td>object</td>
			<td><pre lang="json">
{}
</pre>
</td>
			<td>resources of the Job's containers (`setup` and the `generate-jwk` init container). Empty renders nothing; set it where a ResourceQuota or a LimitRange demands requests and limits, which would otherwise reject the pod and leave the consent-manager without its Secrets.</td>
		</tr>
		<tr>
			<td>consentManagement.setup.serviceAccount.annotations</td>
			<td>object</td>
			<td><pre lang="json">
{}
</pre>
</td>
			<td>annotations of the created ServiceAccount</td>
		</tr>
		<tr>
			<td>consentManagement.setup.serviceAccount.create</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>create the ServiceAccount</td>
		</tr>
		<tr>
			<td>consentManagement.setup.serviceAccount.name</td>
			<td>string</td>
			<td><pre lang="json">
""
</pre>
</td>
			<td>name of the ServiceAccount; empty uses `consent-manager-setup`</td>
		</tr>
		<tr>
			<td>consentManagement.setup.ttlSecondsAfterFinished</td>
			<td>int</td>
			<td><pre lang="json">
300
</pre>
</td>
			<td>seconds a finished Job is kept. Set to null with a self-healing GitOps tool (Argo CD), which would otherwise recreate the Job after every cleanup.</td>
		</tr>
		<tr>
			<td>consentManagement.signingKey.generate</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>generate the receipt signing key (an EC P-256 JWK) once, if `consent-manager-signing-keys` does not exist. Set to false to provide that Secret yourself.</td>
		</tr>
		<tr>
			<td>consentManagement.smtp.existingSecret</td>
			<td>string</td>
			<td><pre lang="json">
""
</pre>
</td>
			<td>existing Secret holding the SMTP credentials; empty sends no credentials</td>
		</tr>
		<tr>
			<td>consentManagement.smtp.passwordKey</td>
			<td>string</td>
			<td><pre lang="json">
"password"
</pre>
</td>
			<td>key of the SMTP password in that Secret</td>
		</tr>
		<tr>
			<td>consentManagement.smtp.userKey</td>
			<td>string</td>
			<td><pre lang="json">
"username"
</pre>
</td>
			<td>key of the SMTP user in that Secret</td>
		</tr>
		<tr>
			<td>managedPostgres.config</td>
			<td>object</td>
			<td><pre lang="json">
{
  "databases": {
    "consent_manager": "consent_manager",
    "tildb": "til"
  },
  "numberOfInstances": 1,
  "patroni": {
    "pg_hba": [
      "local   all all           trust",
      "hostssl all all 0.0.0.0/0 md5",
      "host    all all 0.0.0.0/0 md5"
    ]
  },
  "postgresql": {
    "version": "16"
  },
  "teamId": "trust-anchor",
  "users": {
    "consent_manager": [],
    "til": [
      "createdb"
    ]
  },
  "volume": {
    "size": "1Gi"
  }
}
</pre>
</td>
			<td>config as defined in https://github.com/zalando/postgres-operator/blob/master/charts/postgres-operator/crds/postgresqls.yaml</td>
		</tr>
		<tr>
			<td>managedPostgres.config.databases.consent_manager</td>
			<td>string</td>
			<td><pre lang="json">
"consent_manager"
</pre>
</td>
			<td>the consent-manager's database, owned by its user (fixed name, see the user above)</td>
		</tr>
		<tr>
			<td>managedPostgres.config.users.consent_manager</td>
			<td>list</td>
			<td><pre lang="json">
[]
</pre>
</td>
			<td>the consent-manager's user. Fixed name: the setup Job reads its Zalando secret `consent-manager.postgres.credentials...` and `consent-manager.config.database.url` names the database.</td>
		</tr>
		<tr>
			<td>managedPostgres.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>should it be enabled? Requires the postgres-operator CRDs to be installed before applying the chart</td>
		</tr>
		<tr>
			<td>postgres-operator.configKubernetes.enable_readiness_probe</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td></td>
		</tr>
		<tr>
			<td>postgres-operator.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>should the postgres-operator be installed</td>
		</tr>
		<tr>
			<td>trusted-issuers-list</td>
			<td>object</td>
			<td><pre lang="json">
{
  "database": {
    "dialect": "POSTGRES",
    "existingSecret": {
      "enabled": true,
      "key": "password",
      "name": "til.postgres.credentials.postgresql.acid.zalan.do"
    },
    "host": "postgres",
    "name": "tildb",
    "persistence": true,
    "port": 5432,
    "username": "til"
  },
  "enabled": true,
  "fullnameOverride": "tir"
}
</pre>
</td>
			<td>configuration for the trusted-issuers-list to be deployed as part of the trust-anchor, see https://github.com/FIWARE/helm-charts/tree/main/charts/trusted-issuers-list for all options</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database</td>
			<td>object</td>
			<td><pre lang="json">
{
  "dialect": "POSTGRES",
  "existingSecret": {
    "enabled": true,
    "key": "password",
    "name": "til.postgres.credentials.postgresql.acid.zalan.do"
  },
  "host": "postgres",
  "name": "tildb",
  "persistence": true,
  "port": 5432,
  "username": "til"
}
</pre>
</td>
			<td>connection to the database</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.dialect</td>
			<td>string</td>
			<td><pre lang="json">
"POSTGRES"
</pre>
</td>
			<td>name of the db dialect</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.existingSecret</td>
			<td>object</td>
			<td><pre lang="json">
{
  "enabled": true,
  "key": "password",
  "name": "til.postgres.credentials.postgresql.acid.zalan.do"
}
</pre>
</td>
			<td>configuration for the existing secret to get the passwords from</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.host</td>
			<td>string</td>
			<td><pre lang="json">
"postgres"
</pre>
</td>
			<td>host of the database</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.name</td>
			<td>string</td>
			<td><pre lang="json">
"tildb"
</pre>
</td>
			<td>name of the schema inside the db</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.persistence</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>should persistence be used?</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.port</td>
			<td>int</td>
			<td><pre lang="json">
5432
</pre>
</td>
			<td>host of the database</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.database.username</td>
			<td>string</td>
			<td><pre lang="json">
"til"
</pre>
</td>
			<td>name of the db user</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.enabled</td>
			<td>bool</td>
			<td><pre lang="json">
true
</pre>
</td>
			<td>should it be enabled? set to false if one outside the chart is used.</td>
		</tr>
		<tr>
			<td>trusted-issuers-list.fullnameOverride</td>
			<td>string</td>
			<td><pre lang="json">
"tir"
</pre>
</td>
			<td>allows to set a fixed name for the services</td>
		</tr>
	</tbody>
</table>
<!-- END HELM DOCS -->
