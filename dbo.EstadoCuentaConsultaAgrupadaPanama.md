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
CREATE PROCEDURE [dbo].[EstadoCuentaConsultaAgrupada]
	@Pv_tipoReporte CHAR(1),
	@Pn_AnclaMes	numeric(6,0),
	@Pn_numeroCuenta  INT
AS
BEGIN

	IF @Pv_tipoReporte = 'C'
	BEGIN
		SELECT
			idTipo
			,nombreAgrupamiento
			,orden
			,SUM(MontoUSD) MontoUSD  
		FROM VASA.dbo.EstadoCuentaVista_Det
		WHERE AnclaMes = @Pn_AnclaMes
		and NumeroCuenta = @Pn_numeroCuenta
		and tipoReporte = @Pv_tipoReporte
		group by idTipo
			,nombreAgrupamiento
			,orden
		order by orden asc
	END
	ELSE
	BEGIN
		SELECT
			idTipo
			,nombreAgrupamiento
			,orden
			,SUM(MontoUSD) MontoUSD  
		FROM VASA.dbo.EstadoCuentaVista_Det
		WHERE NumeroCuenta = @Pn_numeroCuenta
		and tipoReporte = @Pv_tipoReporte
		group by idTipo
			,nombreAgrupamiento
			,orden
		order by orden asc
	END
END

GO