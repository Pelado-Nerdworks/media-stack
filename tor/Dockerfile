FROM debian:bookworm-slim

RUN apt-get update && \
    apt-get install -y --no-install-recommends tor obfs4proxy && \
    rm -rf /var/lib/apt/lists/*

COPY torrc /etc/tor/torrc

RUN chown -R debian-tor:debian-tor /var/lib/tor /etc/tor/torrc

EXPOSE 9050

USER debian-tor
CMD ["tor", "-f", "/etc/tor/torrc"]
