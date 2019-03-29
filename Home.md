 USE [DIGIENT]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
	-- =============================================
	-- Author:		Martin Pastora
	-- Create date: 26/06/2018
	-- Description:	Procedimiento de consulta del
	-- estado de cuenta por cuenta
	-- =============================================
CREATE PROCEDURE [dbo].[EstadoCuentaConsultaCorte]
	@Pv_tipoReporte CHAR(1),
	@Pn_AnclaMes	numeric(6,0),
	@Pn_numeroCuenta  INT
AS
BEGIN

	SELECT
		FechaCorte, 
		NumeroCuenta, 
		Producto,
		GrupoAfinidad,
		nombreMercadeable,
		NombreTitular, 
		Correo, 
		NumeroTarjeta, 
		Periodo, 
		SaldoActualHNL, 
		SaldoActualUSD, 
		PagoMinimoHNL, 
		PagoMinimoUSD, 
		PagoAtrasadoHNL, 
		PagoAtrasadoUSD, 
		FechaMaximaPagoLetras, 
		SaldoAntHNL, 
		SaldoAntUSD, 
		MonedaLimite, 
		CONVERT(NUMERIC(16,2),ROUND(LimiteCompra,2,1)) AS LimiteCompra, 
		CONVERT(NUMERIC(16,2),ROUND(LimiteDisponible,2,1)) AS LimiteDisponible, 
		CONVERT(NUMERIC(16,2),ROUND(MontoExtra, 2,1)) AS MontoExtra,
		CONVERT(NUMERIC(16,2),ROUND(SaldoExtra, 2,1)) AS SaldoExtra,
		CONVERT(NUMERIC(16,2),ROUND(DisponibleExtra, 2,1)) AS DisponibleExtra,
		CONVERT(NUMERIC(16,2),ROUND(InteresAdeudadosHNL, 2)) AS InteresAdeudadosHNL, 
		CONVERT(NUMERIC(16,2),ROUND(InteresAdeudadosUSD, 2)) AS InteresAdeudadosUSD,
		CONVERT(NUMERIC(16,2),ROUND(InteresesDevengadosHNL, 2)) AS InteresesDevengadosHNL,
		CONVERT(NUMERIC(16,2),ROUND(InteresesDevengadosUSD, 2)) AS InteresesDevengadosUSD,
		CONVERT(NUMERIC(16,2),ROUND(InteresProyectadosHNL, 2)) AS InteresProyectadosHNL, 
		CONVERT(NUMERIC(16,2),ROUND(InteresProyectadosUSD, 2)) AS InteresProyectadosUSD, 
		TasaInteresHNL, 
		TasaInteresUSD, 
		DiasMoraHNL, 
		DiasMoraUSD, 
		CuotasVencidasHNL, 
		CuotasVencidasUSD, 
		DiasPagoDeuda,
		productoDigient,
		puntosGanadosMes,
		puntosTotales,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoHNL,2,1)) AS ahorroAcumuladoHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoUSD,2,1)) AS ahorroAcumuladoUSD,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioActualHNL,2,1)) AS ahorroAnioActualHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioActualUSD,2,1)) AS ahorroAnioActualUSD,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioPasadoHNL,2,1)) AS ahorroAnioPasadoHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioPasadoUSD,2,1)) AS ahorroAnioPasadoUSD,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoMesHNL,2,1)) AS ahorroAcumuladoMesHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoMesUSD,2,1)) AS ahorroAcumuladoMesUSD
	FROM DIGIENT.dbo.EstadoCuentaVista_Enc
	WHERE AnclaMes = @Pn_AnclaMes
	and NumeroCuenta = @Pn_numeroCuenta
	and tipoReporte = @Pv_tipoReporte

END

GO