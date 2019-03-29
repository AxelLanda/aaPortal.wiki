USE [VASA]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
	-- =============================================
	-- Author:		Martin Pastora
	-- Create date: 10/09/2018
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
		SaldoActualUSD,
		SaldoActualUSD_CF, 
		PagoMinimoUSD, 
		FechaMaximaPagoLetras,  
		SaldoAntUSD, 
		MonedaLimite, 
		CONVERT(NUMERIC(16,2),CONVERT(NVARCHAR,ROUND(LimiteCompra,2,1))) AS LimiteCompra, 
		CONVERT(NUMERIC(16,2),CONVERT(NVARCHAR,ROUND(LimiteDisponible,2,1))) AS LimiteDisponible, 
		MontoExtra,
		SaldoExtra,
		CONVERT(NUMERIC(16,2),CONVERT(NVARCHAR,ROUND(DisponibleExtra,2,1))) AS DisponibleExtra,
		cuotasAplicadas,
		TasaInteresUSD,
		SaldoIntra,
		DiasMoraUSD, 
		CuotasVencidasUSD, 
		puntosTotales,
		ahorroAcumuladoUSD, 
		ahorroAnioActualUSD
	FROM VASA.dbo.EstadoCuentaVista_Enc
	WHERE AnclaMes = @Pn_AnclaMes
	and NumeroCuenta = @Pn_numeroCuenta
	and tipoReporte = @Pv_tipoReporte

END

GO