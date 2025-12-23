/**
 * Calcula el precio final aplicando un porcentaje de descuento.
 */
public double aplicarDescuento(double precioBase, double porcentaje) {
    // Si el descuento es cero o negativo, devolvemos el precio original
    if (porcentaje <= 0) {
        return precioBase;
    }

    // Calculamos el monto a restar
    double ahorro = precioBase * (porcentaje / 100);
    
    // Retornamos el precio final tras la rebaja
    return precioBase - ahoro;
}
