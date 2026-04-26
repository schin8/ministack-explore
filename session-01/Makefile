.DEFAULT_GOAL := help

.PHONY: help e2e-start-environment e2e-stop-environment e2e-logs

MINISTACK_CONTAINER ?= ministack
MINISTACK_IMAGE ?= ministackorg/ministack
MINISTACK_PORT ?= 4566
MINISTACK_DATA_VOLUME ?= ministack-data

help:
	@printf "\033[1;36mMiniStack targets\033[0m\n\n"
	@printf "  \033[1;32m%-24s\033[0m %s\n" "e2e-start-environment" "Start or create the MiniStack container"
	@printf "  \033[1;32m%-24s\033[0m %s\n" "e2e-stop-environment" "Stop the MiniStack container"
	@printf "  \033[1;32m%-24s\033[0m %s\n" "e2e-logs" "Follow MiniStack container logs"

e2e-start-environment:
	@status="$$(docker inspect -f '{{.State.Status}}' $(MINISTACK_CONTAINER) 2>/dev/null || true)"; \
	if [ "$$status" = "running" ]; then \
		echo "$(MINISTACK_CONTAINER) is already running"; \
	elif [ -n "$$status" ]; then \
		docker start $(MINISTACK_CONTAINER); \
	else \
		docker run -d \
			--name $(MINISTACK_CONTAINER) \
			-e S3_PERSIST=1 \
			-p $(MINISTACK_PORT):4566 \
			-v $(MINISTACK_DATA_VOLUME):/var/lib/ministack \
			-v /var/run/docker.sock:/var/run/docker.sock \
			$(MINISTACK_IMAGE); \
	fi

e2e-stop-environment:
	@docker stop $(MINISTACK_CONTAINER)

e2e-logs:
	@docker logs -f $(MINISTACK_CONTAINER)
