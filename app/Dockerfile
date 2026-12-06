# Image de base figee (pas "latest") : reproductible et rollback verifiable.
# Amelioration possible : epingler aussi par empreinte (@sha256:...), car un
# tag Docker reste modifiable par son editeur (meme lecon que Trivy, mars 2026).
FROM wordpress:6.8-php8.3-apache

# Version affichee sur le site : initiales + numero
ARG VERSION=tb1
ENV KACTUS_VERSION=${VERSION}

# Plugin "must-use" qui affiche la version en pied de page
COPY kactus-version.php /usr/src/wordpress/wp-content/mu-plugins/kactus-version.php

# Le disque des envois est monte sur /var/www/html/wp-content/uploads.
# Sans ce dossier dans l'image, le moteur de conteneurs creerait
# wp-content en root, et WordPress (non-root, uid 33) ne pourrait plus y
# copier son code au demarrage. Necessite BuildKit (cas de la CI GitHub),
# qui conserve les modifications faites dans un VOLUME declare.
RUN mkdir -p /var/www/html/wp-content/uploads \
 && chown -R www-data:www-data /var/www/html

LABEL dsi.kactus/dossier="KCT-2026-1911"
