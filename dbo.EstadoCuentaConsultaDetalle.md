USE [VASA]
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
CREATE PROCEDURE [dbo].[EstadoCuentaConsultaDetalle]
	@Pv_tipoReporte CHAR(1),
	@Pn_AnclaMes	numeric(6,0),
	@Pn_numeroCuenta  INT
AS
BEGIN

	IF @Pv_tipoReporte = 'C'
	BEGIN
		SELECT
			CONVERT(NVARCHAR,MovFecha,103) AS MovFecha
			,MovHora
			,Comprobante
			,MovDescripcion
			,Cat 
			,MontoHNL
			,MontoUSD
			,nombreAgrupamientoMov
			,orden
		FROM DIGIENT..EstadoCuentaVista_Det
		WHERE AnclaMes = @Pn_AnclaMes
		and NumeroCuenta = @Pn_numeroCuenta
		and tipoReporte in ('C','N')
		order by orden, MovFecha, MovHora asc
	END
	ELSE
	BEGIN
		SELECT
			CONVERT(NVARCHAR,MovFecha,103) AS MovFecha
			,MovHora
			,Comprobante
			,MovDescripcion
			,Cat 
			,MontoHNL
			,MontoUSD
			,nombreAgrupamientoMov
			,orden
		FROM DIGIENT..EstadoCuentaVista_Det
		WHERE NumeroCuenta = @Pn_numeroCuenta
		and tipoReporte = @Pv_tipoReporte
		order by orden, MovFecha, MovHora asc
	END
END

GO