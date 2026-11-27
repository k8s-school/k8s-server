# Thin wrapper around OpenTofu + Ansible. Pick the flavor on the command line:
#   make up FLAVOR=otel
# Run `make` (or `make help`) to list the available targets.

# Machine file: machines/<NAME>.mk records what a named machine is (FLAVOR,
# SIZE, SCW_PROFILE...), so `make up NAME=fink-dev` needs nothing else. It is
# read only when NAME is given; the command line still overrides each value.
# A SCW_PROFILE exported in the shell that disagrees with the file is an error:
# it means the operator believes they are on another account.
SHELL_SCW_PROFILE := $(if $(filter environment,$(origin SCW_PROFILE)),$(SCW_PROFILE))
ifdef NAME
MACHINE_FILE := $(wildcard machines/$(NAME).mk)
ifneq ($(MACHINE_FILE),)
include $(MACHINE_FILE)
ifneq ($(SHELL_SCW_PROFILE),)
ifneq ($(SHELL_SCW_PROFILE),$(SCW_PROFILE))
$(error SCW_PROFILE=$(SHELL_SCW_PROFILE) in the shell, but $(MACHINE_FILE) says $(SCW_PROFILE): unset it or fix the file)
endif
endif
endif
endif
# tofu, packer, ansible and scw all pick the account from it.
ifdef SCW_PROFILE
export SCW_PROFILE
endif

FLAVOR ?= otel
ZONE ?= fr-par-1
SSH_USER ?= root
TOFU_DIR := tofu
DNS_DIR := tofu/dns
CLUSTERS_DIR := tofu/clusters
ANSIBLE_DIR := ansible

# Machine size, orthogonal to FLAVOR. It selects the tfvars and nothing else:
# the baked image, the group_vars and the inventory keep following FLAVOR, so a
# SIZE variant is the same environment on a different-sized machine, never a
# different environment.
#
# 'otel' ships two sizes and no unsuffixed tfvars — large for the session, small
# to rehearse the labs alone — and defaults to large. The other flavors have a
# single envs/<flavor>.tfvars and no size at all, so SIZE stays undefined there
# and expands to nothing. (A bare `SIZE ?=` would define it as empty and defeat
# the conditional default below, hence the ifeq rather than one assignment.)
#
# All sizes of a flavor share one OpenTofu state, one reserved IP and one DNS
# record, so only one of them exists at a time. Switching size therefore means:
#   make down && make up SIZE=small
# Applying straight over a live server of another size would ask Scaleway to
# change the commercial type AND resize the root volume in place, which it
# refuses. `make down` works off the state, so any SIZE (or none) destroys.
ifeq ($(FLAVOR),otel)
SIZE ?= large
endif
TFVARS := envs/$(FLAVOR)$(if $(SIZE),-$(SIZE)).tfvars

# Participant count for `make configure`, overriding the flavor's group_vars.
# Mainly there to pair with SIZE=small: a validation machine has no room for the
# session headcount. Empty = whatever group_vars/<flavor>.yml says.
NB_USERS ?=
# Number of clusters 'make precreate' brings up at once. Their 'kind load' of
# ~5 GB each is I/O-bound; too many at once saturates the disk.
WAVE ?= 4

# Name of everything created on Scaleway: server, reserved IP tag, image name
# and tag, inventory file. FLAVOR picks what is installed (tfvars, group_vars,
# distro); NAME only picks what it is called, so a flavor can run under a name
# that does not give it away:
#   make provision FLAVOR=openshift NAME=fink-dev
NAME ?= $(FLAVOR)

# Credentials come from a scw profile only (SCW_PROFILE, else active_profile).
# Keys exported in the environment would override the profile behind its back:
# the account no longer matches the profile name the tofu workspace is derived
# from, and scw prints an "overridden by the environment" warning on stdout
# that breaks every `scw ... -o json | jq` below.
SCW_ENV_KEYS := $(strip $(foreach v,SCW_ACCESS_KEY SCW_SECRET_KEY SCW_DEFAULT_PROJECT_ID SCW_DEFAULT_ORGANIZATION_ID,$(if $($(v)),$(v))))
ifneq ($(SCW_ENV_KEYS),)
$(error $(SCW_ENV_KEYS) set in the environment: unset them and select the account with 'export SCW_PROFILE=<profile>' instead)
endif

# One OpenTofu state per Scaleway account: the workspace is named after the scw
# profile in use (SCW_PROFILE, from the shell or the machine file, else the
# config's active_profile; make 4.3 does not pass exports to $(shell)). The profile
# 'default' keeps the historical 'default' workspace; any other one gets its
# own, which TF_WORKSPACE creates on first apply. Without this, switching
# profile would point tofu at resources of another account.
WORKSPACE := $(or $(SCW_PROFILE),$(shell scw config info -o json 2>/dev/null | jq -r '.ProfileName // empty'),default)
TOFU = TF_WORKSPACE=$(WORKSPACE) tofu
# Where the local backend keeps that workspace's state, read by `make status`.
STATE_FILE := $(TOFU_DIR)/$(if $(filter default,$(WORKSPACE)),terraform.tfstate,terraform.tfstate.d/$(WORKSPACE)/terraform.tfstate)

INVENTORY := $(ANSIBLE_DIR)/inventory/$(NAME).ini

# Pull a quoted value out of the flavor's tfvars, e.g. $(call tfvar,dns_zone).
# The DNS state is applied separately (see the `dns` target), so it gets its
# inputs this way instead of reading the file itself — its variables are not the
# same set as the VM state's.
tfvar = $$(grep -E '^[[:space:]]*$(1)[[:space:]]*=' $(TOFU_DIR)/$(TFVARS) | sed -E 's/.*"([^"]+)".*/\1/')

# Shell pipeline printing the Scaleway image IDs tagged for the current NAME
# (one per line). This is how the image is found by tag instead of a pinned id.
# 'flavor=<name>' is the tag of images baked before NAME existed.
IMAGE_TAG = name=$(NAME)
IMAGE_IDS = scw instance image list zone=$(ZONE) -o json | jq -r --arg t "$(IMAGE_TAG)" --arg legacy "flavor=$(NAME)" '.[] | select((.tags // []) | index($$t) or index($$legacy)) | .id'

.DEFAULT_GOAL := help
.PHONY: help init check-tfvars check-owner create-image up dns down configure provision precreate ssh ip ip-reserve fqdn fmt validate delete-image delete-ip delete-dns status \
        cluster cluster-dispatch cluster-list cluster-ssh cluster-down

help: ## Show this help (default target)
	@echo "Training provisioning — usage: make <target> [FLAVOR=k8s|cks|openshift|otel] [SIZE=small] [NAME=<name>]"
	@echo "Current FLAVOR=$(FLAVOR), NAME=$(NAME), tfvars=$(TFVARS), tofu workspace=$(WORKSPACE) (scw profile)$(if $(NB_USERS), nb_users=$(NB_USERS) (override))"
	@echo "SIZE picks the machine for the same flavor (otel: large|small); NB_USERS=<N> overrides the headcount."
	@echo "NAME (default: FLAVOR) names the Scaleway objects; SCW_PROFILE picks the account and its own tofu state."
	@echo "The cluster-* targets take nb=<N> instead, not FLAVOR — see README.md."
	@echo
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) \
	  | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-14s\033[0m %s\n", $$1, $$2}'

init: ## One-time: initialize the OpenTofu working directories (VM + DNS + clusters)
	cd $(TOFU_DIR) && $(TOFU) init
	cd $(DNS_DIR) && tofu init
	cd $(CLUSTERS_DIR) && $(TOFU) init

check-tfvars: ## Fail early when FLAVOR/SIZE name no tfvars file
	@test -f $(TOFU_DIR)/$(TFVARS) || { \
	  echo "ERROR: $(TOFU_DIR)/$(TFVARS) does not exist."; \
	  echo "FLAVOR=$(FLAVOR)$(if $(SIZE), SIZE=$(SIZE)) names no environment. Available:"; \
	  for f in $(TOFU_DIR)/envs/*.tfvars; do \
	    b=$$(basename "$$f" .tfvars); \
	    case "$$b" in \
	      *-*) echo "  FLAVOR=$${b%%-*} SIZE=$${b#*-}" ;; \
	      *)   echo "  FLAVOR=$$b" ;; \
	    esac; \
	  done; \
	  exit 1; }

create-image: ## Build the golden Scaleway image with Packer (locally)
	cd packer && packer init . && packer build -var flavor=$(FLAVOR) -var name=$(NAME) .
	@# Packer prints "An image was created" twice (harmless manifest quirk). The
	@# image is found by its '$(IMAGE_TAG)' tag, so nothing to copy anywhere.
	@ids=$$($(IMAGE_IDS)); n=$$(printf '%s\n' "$$ids" | grep -c .); \
	echo ""; \
	if [ "$$n" -gt 1 ]; then \
	  echo "WARNING: $$n images now carry the tag '$(IMAGE_TAG)':"; \
	  printf '  %s\n' $$ids; \
	  echo "'make up FLAVOR=$(FLAVOR) NAME=$(NAME)' will REFUSE to run until exactly one remains."; \
	  echo "Prune the stale one(s): make delete-image FLAVOR=$(FLAVOR) NAME=$(NAME)  (deletes ALL of them)"; \
	  echo "                    or: scw instance image delete <id> with-snapshots=true"; \
	else \
	  echo "Image built and tagged '$(IMAGE_TAG)' (id: $$ids)."; \
	  echo "Nothing to copy: 'make up FLAVOR=$(FLAVOR) NAME=$(NAME)' resolves it by tag automatically."; \
	fi

# One state per scw profile holds one server: applying another NAME over it
# would destroy that server (its image differs) to boot this one. Refuse, and
# print what to clean. A reserved IP left by another NAME (server already
# down) is reused on purpose — sessions share it, and its DNS record — so it
# only gets a notice.
STATE_ATTR = $$(jq -r '.resources[]? | select(.type=="$(1)") | .instances[0].attributes.$(2) // empty' $(STATE_FILE) 2>/dev/null)

check-owner:
	@srv=$(call STATE_ATTR,scaleway_instance_server,name); \
	if [ -n "$$srv" ] && [ "$$srv" != "$(NAME)" ]; then \
	  echo "ERROR: the tofu state of profile '$(WORKSPACE)' already holds server '$$srv'."; \
	  echo "'make up NAME=$(NAME)' would DESTROY it to boot '$(NAME)' (one server per scw profile)."; \
	  echo "Save what you need on '$$srv', then clean it up:"; \
	  if [ -f "machines/$$srv.mk" ]; then down="make down NAME=$$srv"; else down="make down NAME=$$srv FLAVOR=$(FLAVOR)"; fi; \
	  echo "  $$down    # destroy the server, keep its IP"; \
	  echo "  make delete-ip NAME=$$srv    # optional: release its reserved IP too"; \
	  echo "Or run '$(NAME)' on another account: SCW_PROFILE=<profile>."; \
	  exit 1; \
	fi; \
	ip=$(call STATE_ATTR,scaleway_instance_ip,address); \
	tag=$(call STATE_ATTR,scaleway_instance_ip,tags[0]); \
	if [ -n "$$tag" ] && [ "$$tag" != "$(NAME)" ]; then \
	  echo "Note: reusing reserved IP $$ip, left by '$$tag' (retagged '$(NAME)')."; \
	fi

up: check-tfvars check-owner ## Create/update the VM + reserved IP, and write the Ansible inventory
	@ids=$$($(IMAGE_IDS)); n=$$(printf '%s\n' "$$ids" | grep -c .); \
	if [ "$$n" -gt 1 ]; then \
	  echo "ERROR: $$n images are tagged '$(IMAGE_TAG)' — cannot pick one:"; \
	  printf '  %s\n' $$ids; \
	  echo "Keep a single image for this flavor, then retry. Prune with:"; \
	  echo "  make delete-image FLAVOR=$(FLAVOR) NAME=$(NAME)   (deletes ALL, then rebuild one)"; \
	  echo "  scw instance image delete <id> with-snapshots=true   (targeted)"; \
	  exit 1; \
	elif [ "$$n" -eq 1 ]; then \
	  echo "Using baked image $$ids (tag $(IMAGE_TAG))."; \
	  cd $(TOFU_DIR) && \
	  before=$$($(TOFU) output -raw instance_id 2>/dev/null || true) && \
	  $(TOFU) apply -var-file=$(TFVARS) -var instance_name=$(NAME) -var image_id="$$ids" -auto-approve && \
	  after=$$($(TOFU) output -raw instance_id) && \
	  if [ "$$before" != "$$after" ]; then \
	    ip=$$($(TOFU) output -raw public_ip) && \
	    echo "New server $$after: dropping the old SSH host key of $$ip from known_hosts." && \
	    { ssh-keygen -R "$$ip" >/dev/null 2>&1 || true; }; \
	  fi; \
	else \
	  echo "ERROR: no image tagged '$(IMAGE_TAG)' — nothing to boot."; \
	  echo "There is no fallback distro. Build the golden image first:"; \
	  echo "  make create-image FLAVOR=$(FLAVOR) NAME=$(NAME)"; \
	  exit 1; \
	fi

dns: check-tfvars ## Point the flavor's DNS record at the reserved IP (no-op without dns_zone)
	@# Separate OpenTofu state (tofu/dns): the OVH provider checks its credentials
	@# as soon as it is configured, so keeping it out of the VM state is what lets
	@# a flavor with no domain name run without any OVH credentials at all.
	@# Needs OVH_APPLICATION_KEY / OVH_APPLICATION_SECRET / OVH_CONSUMER_KEY.
	@zone="$(call tfvar,dns_zone)"; sub="$(call tfvar,dns_subdomain)"; \
	if [ -z "$$zone" ]; then \
	  echo "No dns_zone in $(TFVARS): $(FLAVOR) has no public name, nothing to do."; \
	  echo "(Guacamole is then served over plain HTTP — see provisioning/README.md.)"; \
	  exit 0; \
	fi; \
	ip=$$(cd $(TOFU_DIR) && $(TOFU) output -raw public_ip) || \
	  { echo "ERROR: no public_ip in the VM state — run 'make up FLAVOR=$(FLAVOR) NAME=$(NAME)' first."; exit 1; }; \
	echo "Pointing $${sub:-training}.$$zone at $$ip"; \
	cd $(DNS_DIR) && tofu init -input=false >/dev/null && \
	tofu apply -var dns_zone="$$zone" -var dns_subdomain="$${sub:-training}" -var target_ip="$$ip" -auto-approve

configure: ## Run Ansible: participant accounts, repo clones, training clusters
	cd $(ANSIBLE_DIR) && ansible-playbook -i inventory/$(NAME).ini site.yml -e flavor=$(FLAVOR)$(if $(NB_USERS), -e nb_users=$(NB_USERS))

provision: up dns configure precreate ## Full session bring-up (up + dns + configure + precreate)

precreate: ## Pre-create every account's cluster + preload images (no demo), in waves of WAVE=4
	@# Nothing to pre-create unless the flavor gives each account its own kind
	@# cluster. A no-op rather than an error, so 'provision' stays valid for every
	@# flavor: k8s and openshift have no per-account cluster (see README.md).
	@grep -q '^per_user_cluster:[[:space:]]*true' $(ANSIBLE_DIR)/group_vars/$(FLAVOR).yml || { \
	  echo "precreate: FLAVOR=$(FLAVOR) has no per-account kind cluster — nothing to do."; \
	  exit 0; }; \
	nb='$(NB_USERS)'; \
	[ -n "$$nb" ] || nb=$$(sed -n 's/^nb_users:[[:space:]]*\([0-9]\{1,\}\).*/\1/p' $(ANSIBLE_DIR)/group_vars/$(FLAVOR).yml); \
	repo=$$(sed -n 's/^repo_dest:[[:space:]]*"\([^"]*\)".*/\1/p' $(ANSIBLE_DIR)/group_vars/$(FLAVOR).yml); \
	[ -n "$$nb" ] && [ -n "$$repo" ] || { echo "ERROR: could not read nb_users/repo_dest from group_vars/$(FLAVOR).yml"; exit 1; }; \
	ip=$$(cd $(TOFU_DIR) && $(TOFU) output -raw public_ip) || { echo "ERROR: no server (run 'make up FLAVOR=$(FLAVOR) NAME=$(NAME)' first)."; exit 1; }; \
	users="trainer"; for i in $$(seq 1 $$nb); do users="$$users student$$i"; done; \
	echo "precreate: $$nb participants + trainer on $$ip, waves of $(WAVE), clone ~/$$repo"; \
	ssh $(SSH_USER)@$$ip "FLAVOR='$(FLAVOR)' USERS='$$users' REPO='$$repo' WAVE='$(WAVE)' bash -s" < util/precreate.sh
	@# The CI of k8s-school-labs runs each lab page alone, on a 1-node kind: replay
	@# them in the conditions of the session (4-node clusters, shared docker and kernel).
	@if [ "$(FLAVOR)" = cks ]; then \
	  echo; \
	  echo "REMINDER: before the session, replay the CKS lab pages in 2 accounts at the same time."; \
	  echo "In each account, first export the kubeconfig of the common 'kind' cluster, as the participants do:"; \
	  echo "  kind export kubeconfig --name kind"; \
	  echo "  git clone https://github.com/k8s-school/k8s-school-labs && cd k8s-school-labs && ./ci/run-lab.sh -c -k"; \
	fi

# ---------------------------------------------------------------------------
# Lab clusters (labs/0_kubeadm) — two VMs per participant, own OpenTofu state.
#
# These are driven by nb=<N>, not by FLAVOR: they are the same for every
# flavor, and their lifetime is the lab's (about two hours), not the session's.
# Hence the separate state in tofu/clusters — one `destroy` must never
# endanger the other.
# ---------------------------------------------------------------------------

# nb= is the participant count. Refuse anything that is not a positive integer
# here rather than letting `tofu apply` fail halfway: this is the one command a
# trainer types under time pressure at the start of a lab.
define require_nb
	case "$(nb)" in \
	  '') echo "ERROR: nb=<N> is required, e.g. 'make $@ nb=10' for 10 participants."; exit 1 ;; \
	  *[!0-9]*) echo "ERROR: nb must be a positive integer, got '$(nb)'."; exit 1 ;; \
	  0) echo "ERROR: nb must be greater than 0."; exit 1 ;; \
	esac
endef

cluster: ## Boot nb=<N> two-node kubeadm clusters, one per participant
	@$(require_nb); \
	cd $(CLUSTERS_DIR) && $(TOFU) apply -var cluster_count=$(nb) -auto-approve
	@echo ""
	@cd $(CLUSTERS_DIR) && $(TOFU) output -raw summary
	@echo ""
	@echo "Next: make cluster-dispatch   (hands the access to the student<N> accounts)"
	@echo "      make cluster-install    (only for the upgrade lab: installs Kubernetes as the kubeadm lab does)"

cluster-dispatch: ## Give each participant the ssh access to their own cluster
	@# Reads tofu/clusters/../../ansible/data/clusters.yml, written by `make cluster`.
	@# Runs against the training server, so it uses that flavor's inventory.
	cd $(ANSIBLE_DIR) && ansible-playbook -i inventory/$(NAME).ini lab-clusters.yml -e flavor=$(FLAVOR)

cluster-install: ## Install Kubernetes on every lab cluster, by running the kubeadm lab page (LABS_DIR=<checkout> to test local changes)
	@ips=$$(cd $(CLUSTERS_DIR) && $(TOFU) output -json node_ips 2>/dev/null) && [ "$$ips" != "{}" ] || { \
	  echo "ERROR: no lab cluster, run 'make cluster nb=<N>' first."; exit 1; }; \
	LABS_DIR='$(LABS_DIR)' util/cluster-install.sh "$$ips"

cluster-list: ## Print the participant-to-address table
	@cd $(CLUSTERS_DIR) && $(TOFU) output -raw summary
	@echo ""

cluster-ssh: ## SSH to a lab node as the trainer: make cluster-ssh node=student3-1
	@if [ -z "$(node)" ]; then \
	  echo "ERROR: node=<name> is required, e.g. 'make cluster-ssh node=student3-1'."; exit 1; \
	fi; \
	ip=$$(cd $(CLUSTERS_DIR) && $(TOFU) output -json node_ips | jq -r --arg n "$(node)" '.[$$n] // empty'); \
	if [ -z "$$ip" ]; then \
	  echo "ERROR: no node named '$(node)' in the state. Known nodes:"; \
	  (cd $(CLUSTERS_DIR) && $(TOFU) output -json node_ips | jq -r 'keys[]' | sed 's/^/  /'); \
	  exit 1; \
	fi; \
	ssh ubuntu@"$$ip"

cluster-down: ## Destroy every lab cluster (VMs AND their IPs)
	@# cluster_count is a required variable but irrelevant to a destroy, which
	@# works off the state and not the configuration — pass a placeholder just to
	@# satisfy it, the same way `down` passes image_id=unused-on-destroy.
	@# Unlike the training server's reserved IP, nothing here carries
	@# prevent_destroy: a lab IP that outlives its VM is billed for nothing.
	cd $(CLUSTERS_DIR) && $(TOFU) destroy -var cluster_count=1 -auto-approve
	@echo ""
	@echo "Check nothing is left behind:"
	@echo "  scw instance server list tags.0=kubeadm-lab"
	@echo "  scw instance ip list tags.0=kubeadm-lab"


ip-reserve: check-tfvars ## Reserve the flavor's public IP only, no VM (to send it to the client ahead of the session)
	@# Same state and resource as `make up`, so the VM booted later lands on this
	@# IP. A plain `scw instance ip create` would live outside the state and
	@# `make up` would reserve a second one. image_id is a required var but
	@# irrelevant here — pass a placeholder, as `down` does.
	@# The state is shared by all flavors: refuse while a server exists, else the
	@# apply would retag the IP of the session in progress instead of adding one.
	@if [ -f $(TOFU_DIR)/terraform.tfstate ] && \
	   jq -e '.resources[] | select(.type == "scaleway_instance_server")' $(TOFU_DIR)/terraform.tfstate >/dev/null; then \
	  echo "ERROR: a server exists in the OpenTofu state — a session is in progress."; \
	  echo "Run 'make down' first (it keeps the IP), or 'make up FLAVOR=$(FLAVOR)' to boot it."; \
	  exit 1; \
	fi
	cd $(TOFU_DIR) && tofu apply -target=scaleway_instance_ip.main -var-file=$(TFVARS) -var image_id=unused-ip-only -auto-approve
	@echo ""
	@echo "Reserved IP for $(FLAVOR): $$(cd $(TOFU_DIR) && tofu output -raw public_ip)"
	@echo "'make provision FLAVOR=$(FLAVOR)' will boot the VM on it."

down: check-tfvars ## Destroy the VM only (keeps the reserved IP for the next session)
	@# A blanket `tofu destroy` would try to delete the IP too, which has
	@# prevent_destroy set. Target the server so the IP (and its state) survive;
	@# null_resource.wait_for_ssh is torn down with it as a dependent.
	@# image_id is a required var but irrelevant to a targeted destroy — pass a
	@# placeholder just to satisfy it.
	cd $(TOFU_DIR) && $(TOFU) destroy -target=scaleway_instance_server.main -var-file=$(TFVARS) -var image_id=unused-on-destroy -auto-approve

delete-image: ## Delete every Scaleway image (+ snapshot) tagged name=<NAME>
	@ids=$$($(IMAGE_IDS)); \
	if [ -z "$$ids" ]; then echo "No image tagged '$(IMAGE_TAG)', nothing to delete"; exit 0; fi; \
	for img in $$ids; do \
	  echo "Deleting Scaleway image $$img (with snapshot)"; \
	  scw instance image delete "$$img" with-snapshots=true; \
	done

delete-ip: ## Release the reserved (floating) IP tagged <NAME>
	@name='$(NAME)'; \
	ip_id=$$(scw instance ip list tags.0="$$name" | grep -w "$$name" | awk '{print $$1}'); \
	if [ -z "$$ip_id" ]; then echo "No reserved IP tagged $$name, nothing to delete"; exit 0; fi; \
	echo "Deleting reserved IP $$ip_id (tag $$name)"; \
	scw instance ip delete "$$ip_id"

delete-dns: check-tfvars ## Remove the DNS record for this flavor (the reserved IP is untouched)
	@zone="$(call tfvar,dns_zone)"; \
	if [ -z "$$zone" ]; then echo "No dns_zone in $(TFVARS), nothing to delete"; exit 0; fi; \
	cd $(DNS_DIR) && tofu destroy -auto-approve \
	  -var dns_zone="$$zone" -var dns_subdomain="$(call tfvar,dns_subdomain)" -var target_ip=unused-on-destroy

status: ## Show what exists right now on the account (i.e. what is billed) + DNS
	@# Read from the provider, not from the OpenTofu state: the point is to spot
	@# everything still alive after a session, including what the state does not
	@# know about — an image from a past build, a volume left behind by a deleted
	@# server, a snapshot. Those keep billing while nothing runs.
	@command -v scw >/dev/null || { echo "scw CLI not found (see install-tools.sh)"; exit 1; }
	@echo "== Instances (zone $(ZONE)) =="
	@scw instance server list zone=$(ZONE) -o json | jq -r \
	  'if length == 0 then "  (none)" else .[] | "  \(.name)  [\(.state)]  \(.commercial_type)  \(.public_ip.address // "no ip")  tags=[\(.tags | join(","))]" end'
	@echo
	@echo "== Reserved IPs (billed even while detached) =="
	@scw instance ip list zone=$(ZONE) -o json | jq -r \
	  'if length == 0 then "  (none)" else .[] | "  \(.address)  \(if .server then "attached to \(.server.name)" else "DETACHED" end)  tags=[\(.tags | join(","))]" end'
	@echo
	@echo "== Images (name-tagged ones are what 'make up' boots) =="
	@scw instance image list zone=$(ZONE) -o json | jq -r \
	  'if length == 0 then "  (none)" else .[] | "  \(.name)  tags=[\(.tags | join(","))]  \(.creation_date[0:10])  id=\(.id)" end'
	@echo
	@echo "== Block volumes attached to nothing (billed all the same) =="
	@# Two known sources: a `make down` leaves the server's root volume behind, and
	@# Packer used to leak one per build (fixed by remove_volume in image.pkr.hcl —
	@# a leftover named after the source image means a build predating it). Grouped
	@# by name+size with the date span, else one line each buries the report.
	@# Delete them by id: scw block volume list zone=$(ZONE) / scw block volume delete <id>
	@scw block volume list zone=$(ZONE) -o json | jq -r '[.[] | select((.references // []) | length == 0)] | if length == 0 then "  (none)" else (group_by(.name, .size)[] | "  \(length)x  \(.[0].name)  \(.[0].size / 1000000000 | floor) GB each  (\(min_by(.created_at).created_at[0:10]) -> \(max_by(.created_at).created_at[0:10]))"), "  -> \(map(.size) | add / 1000000000 | floor) GB in \(length) unattached volume(s)" end'
	@echo
	@echo "== Block snapshots (billed; an image IS a snapshot, hence the cross-check) =="
	@# A snapshot listed as backing an image is not waste — it is the image `make
	@# up` boots. Only the orphans are: `scw instance image delete` without
	@# with-snapshots=true leaves one behind every time.
	@imgs=$$(scw instance image list zone=$(ZONE) -o json | jq -c '[.[] | {id: .root_volume.id, name: .name}]'); \
	scw block snapshot list zone=$(ZONE) -o json | jq -r --argjson imgs "$$imgs" 'if length == 0 then "  (none)" else (.[] | . as $$s | ($$imgs | map(select(.id == $$s.id)) | first) as $$img | "  \(.name)  \(.size / 1000000000 | floor) GB  \(if $$img then "backs image \($$img.name)" else "ORPHAN  id=\(.id)" end)"), ([.[] | select(.id as $$i | ($$imgs | map(.id) | index($$i)) | not)] | "  -> \(map(.size) | add // 0 | . / 1000000000 | floor) GB in \(length) orphan snapshot(s)") end'
	@echo
	@echo "== OpenTofu state (workspace $(WORKSPACE), i.e. scw profile $(WORKSPACE)) =="
	@# One state per scw profile: it holds whichever NAME `make up` last applied
	@# on that account, not necessarily NAME=$(NAME) — the server name below says which.
	@if [ ! -f $(STATE_FILE) ]; then echo "  vm: no state yet (never ran 'make up' with this profile)"; else \
	  name=$$(jq -r '.resources[] | select(.type == "scaleway_instance_server") | .instances[0].attributes.name' $(STATE_FILE)); \
	  ip=$$(cd $(TOFU_DIR) && $(TOFU) output -raw public_ip 2>/dev/null); \
	  if [ -n "$$name" ]; then echo "  vm: $$name present at $$ip"; \
	  else echo "  vm: destroyed, reserved ip kept ($$ip)"; fi; fi
	@zone="$(call tfvar,dns_zone)"; \
	if [ -z "$$zone" ]; then echo "  dns: no dns_zone in $(TFVARS) — $(FLAVOR) is served over plain HTTP"; \
	elif [ ! -f $(DNS_DIR)/terraform.tfstate ]; then echo "  dns: $(call tfvar,dns_subdomain).$$zone declared in $(TFVARS) but never applied — run 'make dns'"; \
	else echo "  dns: $$(cd $(DNS_DIR) && tofu output -raw fqdn 2>/dev/null) -> $$(cd $(DNS_DIR) && tofu output -raw target_ip 2>/dev/null)"; fi

ip: ## Print the instance public IP
	cd $(TOFU_DIR) && $(TOFU) output -raw public_ip

fqdn: ## Print the public name of the instance (empty when no dns_zone)
	@cd $(TOFU_DIR) && $(TOFU) output -raw fqdn

ssh: ## SSH to the VM as root (admin access via the operator key). Override user: make ssh SSH_USER=student1
	ssh $(SSH_USER)@$$(cd $(TOFU_DIR) && $(TOFU) output -raw public_ip)

fmt: ## Format the OpenTofu and Packer files
	cd $(TOFU_DIR) && tofu fmt -recursive
	cd packer && packer fmt .

validate: ## Validate the OpenTofu configuration (VM + DNS + clusters)
	cd $(TOFU_DIR) && tofu validate
	cd $(DNS_DIR) && tofu validate
	cd $(CLUSTERS_DIR) && tofu validate
