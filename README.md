# Roteirizador de entregas

Página única (index.html) que monta a rota de entregas a partir de endereços colados ou de fotos das etiquetas.

- Lê destinatário e endereço das fotos (Tesseract.js, no próprio navegador) para conferência.
- Agrupa pelo bairro da etiqueta e junta a mesma rua escrita de formas diferentes.
- Ordena bairro por bairro e rua por rua, ou pelo menor caminho, a partir do ponto de partida.
- Mostra as paradas no mapa (OpenStreetMap), distância e tempo total, e abre a rota no Google Maps.

Busca de endereços: Nominatim (OpenStreetMap), CEP: ViaCEP, trajeto: OSRM. São serviços gratuitos com limite de uso; a página busca um endereço por segundo e guarda os resultados no navegador. Nomes e endereços ficam só no navegador de quem usa.
