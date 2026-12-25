# Optional Matter bridge for the Audio Control zones (docs: haac.mcjel.com/matter/).
# Home Assistant Matter Hub, pinned by version AND digest. OFF unless the device
# variable HAAC_MATTER=1 is set, and it refuses to start without a web-page login.
FROM ghcr.io/riddix/home-assistant-matter-hub:2.1.2@sha256:ae694110c3687dbd937342cdc9a929c687d7d05fad668ab550c6637aad2388b9
COPY haac-matter-start.sh /usr/local/bin/haac-matter-start.sh
RUN chmod +x /usr/local/bin/haac-matter-start.sh
CMD ["/usr/local/bin/haac-matter-start.sh"]
