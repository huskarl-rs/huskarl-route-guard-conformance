FROM golang:1.27.5-bookworm@sha256:d4287285014a0f2664e06158c254c19ac707abbdc2120e66cf6a5b6b6d29ed8f AS build
WORKDIR /fixture
ENV GOTOOLCHAIN=local
COPY go.mod main.go ./
RUN test -z "$(gofmt -l main.go)" && go vet ./... && CGO_ENABLED=0 go build -trimpath -o /server .

FROM scratch
COPY --from=build /server /server
ENV GODEBUG=httpmuxgo121=0
USER 65534:65534
ENTRYPOINT ["/server"]
